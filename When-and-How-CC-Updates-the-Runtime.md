# Introduction

There are multiple paths through which CC updates the runtime (Diego or Eirini). There are multiple paths and they can be hidden and circuitous. As a result, it can be difficult to reason about whether an API interaction will update the runtime.

# Overview

The two main methods for updating the runtime are the [`ProcessObserver`](https://github.com/cloudfoundry/cloud_controller_ng/blob/4b199d80c149607852c5d4dd3086480ff5521f06/lib/cloud_controller/process_observer.rb) class and the [`Diego::Sync`](https://github.com/cloudfoundry/cloud_controller_ng/blob/4b199d80c149607852c5d4dd3086480ff5521f06/app/jobs/diego/sync.rb) job. The `ProcessObserver` triggers when certain fields are updated on processes and immediately update the runtime. The `Diego::Sync` job runs periodically and will update the runtime if certain fields have changed on the process.

# Details

## Process Version

To understand if a change to a process will automatically propagate to the runtime, one must first understand process versioning. When one or more of a [specific set of fields](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/desire_app_handler.rb#L5) [are updated](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/app/models/runtime/process_model.rb#L325), then the process's version will be updated to a [new random guid](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/app/models/runtime/process_model.rb#L355-L357). Changing a process's version will then result in the process's LRP changing as will be demonstrated in coming sections.

## Process Observer

`ProcessObserver` triggers when changes to processes are committed to to the database. It is called using `after_commit` hooks in the [after_save](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/app/models/runtime/process_model.rb#L543) and [after_destroy](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/app/models/runtime/process_model.rb#L392) model hooks. 

> Note: Because most of Cloud Controller unit tests depend on database transactions, these `after_commit` hooks don't trigger in tests, unless you switch the test's database isolation to `:truncation`.

If the process's [`state`, `diego`, `enable_ssh`, or `ports` fields](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/process_observer.rb#L22) are updated the the `ProcessObserver` will [start or updated](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/process_observer.rb#L40) the process. Note that this method name is a bit confusing, because, as we will see, the `Runner.start` method will also update running processes.

Focusing on the Diego case, [`Diego::Runner#start`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/runner.rb#L22-L24) directly forwards on to [`Diego::Messenger#send_desire_request`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/messenger.rb#L26-L29), which then forwards on to the [`Diego::DesireAppHandler.create_or_update_app`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/desire_app_handler.rb#L5), where it is finally revealed that we will also be updated an existing process, not just creating new processes.

Here is where the process version comes into play. The `Diego::DesireAppHandler` checks to see if the process has a matching LRP. To do this, it uses [Diego::BbsAppsClient#get_app](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/bbs_apps_client.rb#L42), which in turn uses `Diego::ProcessGuid`. Here we see that the LRP is identified using a [combination of the process's guid and it's version](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/process_guid.rb#L4-L6). This means if the process's version has changed since Diego was last updated, `Diego::BbsAppsClient` will not find a matching LRP for the process.

If a matching LRP is found (e.g. the process's version hasn't changed), then [`Diego::BbsAppsClient#update_app`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/bbs_apps_client.rb#L25) is called. Note that [only `instances`, `updated_at`, and `routes`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/app_recipe_builder.rb#L38-L42) can be updated on an LRP. Changing other fields will require creating a new LRP.

If a matching LRP is NOT found (e.g. the process is new or the version has changed), then [`Diego::BbsAppsClient#desire_app`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/bbs_apps_client.rb#L9) to create a new LRP for the process.

> Open Question: What happens to the old LRP? Do we wait for the sync job to sweep it up? 

## Sync Job

The Diego sync job runs every [30 seconds](https://bosh.io/jobs/cloud_controller_clock?source=github.com/cloudfoundry/capi-release&version=1.98.0#p%3dcc.diego_sync) (by default) on the [Cloud Controller Clock](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/clock/scheduler.rb#L55-L62). When the sync job runs, it checks to make sure that CC's processes match the LRPs in Diego using [`Diego::ProcessesSync`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/app/jobs/diego/sync.rb#L17).

`Diego::ProcessesSync` loops over all the processes in the ccdb and checks if there is a corresponding LRP in Diego. To do this comparison, it again uses `Diego::ProcessGuid`. Remember that this class identifies processes using a [combination of the process's guid and it's version](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/process_guid.rb#L4-L6).

At this point, the sync job behaves very similarly to the `ProcessObserver`. If a matching LRP is found _and the process's `updated_at` is different than the LRP's_, then it calls [`Diego::BbsAppsClient#update_app`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/bbs_apps_client.rb#L25). If a matching LRP is NOT found, then it calls [`Diego::BbsAppsClient#desire_app`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/bbs_apps_client.rb#L9).

Finally, the sync job [deletes all remaining LRPs that haven't been matched to a process](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/processes_sync.rb#L46-L52).

### Manifests

## Restart Action

## Tasks

## Deployments

