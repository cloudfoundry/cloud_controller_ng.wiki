# Introduction

There are multiple paths through which CC updates the runtime (Diego or Eirini). These paths are often hidden and circuitous. As a result, it can be difficult to reason about whether an API interaction will update the runtime.

This document aims to be descriptive of the current world rather than prescriptive of a future world. We will change and improve things, so this document may drift out of alignment with reality. Also, this stuff is complicated, so this document will probably get some things wrong.

# Overview

The two main methods for updating the runtime are the [`ProcessObserver`](https://github.com/cloudfoundry/cloud_controller_ng/blob/4b199d80c149607852c5d4dd3086480ff5521f06/lib/cloud_controller/process_observer.rb) class and the [`Diego::Sync`](https://github.com/cloudfoundry/cloud_controller_ng/blob/4b199d80c149607852c5d4dd3086480ff5521f06/app/jobs/diego/sync.rb) job. The `ProcessObserver` triggers when certain fields are updated on processes and immediately updates the runtime. The `Diego::Sync` job runs periodically and will update the runtime if certain fields have changed on the process.

# Details

## Base Case

In general, fields on the Cloud Controller API are desired state and do not necessarily reflect the actual state of the runtime. By default, changing a field on the API will not automatically update the runtime unless you restart your application (for example: security groups, environment variables, disk). That said, there are numerous exceptions, which we will explore below. 

## Process Version

To understand if a change to a process will automatically propagate to the runtime, one must first understand process versioning. When a proccess's [`state`, `memory`, `health_check_type`, `health_check_http_endpoint`, or `ports`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/desire_app_handler.rb#L5) fields [are updated](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/app/models/runtime/process_model.rb#L325), then the process's version will be updated to a [new random guid](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/app/models/runtime/process_model.rb#L355-L357). Changing a process's version will then result in the process's LRP changing as will be demonstrated in coming sections.

### Manifest Bypassing Version

Server side manifests are special-case'd to [skip updating process versions](https://github.com/cloudfoundry/cloud_controller_ng/blob/c5865d92b83cfecae584d852a379783602eb9ac0/app/actions/app_apply_manifest.rb#L41) if the `memory` field is provided. This means that as long as the process memory is set in the manifest, the process [version will not change](https://github.com/cloudfoundry/cloud_controller_ng/blob/c5865d92b83cfecae584d852a379783602eb9ac0/app/models/runtime/process_model.rb#L341), regardless of what other fields are changed on the process.

> Open Question: Why does this not apply to other manifest fields like `health_check_type` and `health_check_http_endpoint`? 

## Process Observer

`ProcessObserver` triggers when changes to processes are committed to to the database. It is called using `after_commit` hooks in the [after_save](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/app/models/runtime/process_model.rb#L543) and [after_destroy](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/app/models/runtime/process_model.rb#L392) model hooks. 

> Note: Because most of Cloud Controller unit tests use transactions for database isolation, these `after_commit` hooks don't trigger in tests. To trigger the hooks, switch the test's database isolation to `:truncation`.

If the process's [`state`, `diego`, `enable_ssh`, or `ports` fields](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/process_observer.rb#L22) are updated the the `ProcessObserver` will [start or update](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/process_observer.rb#L40) the process. Note that this method name is a bit confusing, because, as we will see, the `Runner.start` method will also update already running processes.

Focusing on the Diego case, [`Diego::Runner#start`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/runner.rb#L22-L24) directly forwards on to [`Diego::Messenger#send_desire_request`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/messenger.rb#L26-L29), which then forwards on to the [`Diego::DesireAppHandler.create_or_update_app`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/desire_app_handler.rb#L5), where it is finally revealed that we will also be updated an existing process, not just creating new processes.

Here is where the process version comes into play. The `Diego::DesireAppHandler` checks to see if the process has a matching LRP. To do this, it uses [Diego::BbsAppsClient#get_app](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/bbs_apps_client.rb#L42), which in turn uses `Diego::ProcessGuid`. Here we see that the LRP is identified using a [combination of the process's guid and it's version](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/process_guid.rb#L4-L6). This means if the process's version has changed since Diego was last updated, `Diego::BbsAppsClient` will not find a matching LRP for the process.

If a matching LRP is found (e.g. the process's version hasn't changed), then [`Diego::BbsAppsClient#update_app`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/bbs_apps_client.rb#L25) is called. Note that [only `instances`, `updated_at`, and `routes`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/app_recipe_builder.rb#L38-L42) can be updated on an LRP. Changing other fields will require creating a new LRP.

If a matching LRP is NOT found (e.g. the process is new or the version has changed), then [`Diego::BbsAppsClient#desire_app`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/bbs_apps_client.rb#L9) creates a new LRP for the process.

> Open Question: What happens to the old LRP? Do we wait for the sync job to sweep it up? 

### Instances

If none of the above fields are updated and the [`instances` field is updated](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/process_observer.rb#L24), then the process will be scaled via [`Diego::Runner#scale`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/process_observer.rb#L44).

If the process's package is currently pending (calculating this is a [whole can of worms](https://github.com/cloudfoundry/cloud_controller_ng/blob/118677a7d517e89c2222b9630215bbfb69662885/app/models/runtime/helpers/package_state_calculator.rb#L10-L18)), then [nothing happens](https://github.com/cloudfoundry/cloud_controller_ng/blob/master/lib/cloud_controller/diego/runner.rb#L19). In this case [the sync job will be responsible for eventually scaling the process](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/runner.rb#L17).

> Open Question: In the v3 world, does this flow make sense? Theoretically uploading a new package should be independent from scaling the process.

If the process's package is NOT pending, it will call `Diego::Messenger#send_desire_request` and re-join the flow above.

## Sync Job

The runtime sync job runs every [30 seconds](https://bosh.io/jobs/cloud_controller_clock?source=github.com/cloudfoundry/capi-release&version=1.98.0#p%3dcc.diego_sync) (by default) on the [Cloud Controller Clock](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/clock/scheduler.rb#L55-L62). Again focusing on Diego, when the sync job runs, it checks to make sure that CC's processes match the LRPs in Diego using [`Diego::ProcessesSync`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/app/jobs/diego/sync.rb#L17).

`Diego::ProcessesSync` loops over all the processes in the ccdb and checks if there is a corresponding LRP in Diego. To do this comparison, it again uses `Diego::ProcessGuid`. Remember that this class identifies processes using a [combination of the process's guid and it's version](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/process_guid.rb#L4-L6).

At this point, the sync job behaves very similarly to the `ProcessObserver`. If a matching LRP is found _and the process's `updated_at` is different than the LRP's_, then it calls [`Diego::BbsAppsClient#update_app`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/bbs_apps_client.rb#L25). If a matching LRP is NOT found, then it calls [`Diego::BbsAppsClient#desire_app`](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/bbs_apps_client.rb#L9).

Finally, the sync job [deletes all remaining LRPs that haven't been matched to a process](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/diego/processes_sync.rb#L46-L52).

## Restart Action

The [`AppRestart`](https://github.com/cloudfoundry/cloud_controller_ng/blob/c5865d92b83cfecae584d852a379783602eb9ac0/app/actions/app_restart.rb#L5) action is a special way to reach into the runtime without going through the `ProcessObserver` or the `Diego::Sync` job. 

The `ProcessObserver` [will not fail](https://github.com/cloudfoundry/cloud_controller_ng/blob/18e857d939e43687975f0e98d3c37334a5df97b1/lib/cloud_controller/process_observer.rb#L47-L51) if there are difficulties communicating with Diego (since the sync job will be around to clean up later). This means that stopping an app will not guarantee that the app is actually stopped in the runtime. `AppRestart` aims to make sure that the app's processes are actually stopped before starting them again.

To do this, the `AppRestart` action calls [`ProcessRestart.restart`](https://github.com/cloudfoundry/cloud_controller_ng/blob/c5865d92b83cfecae584d852a379783602eb9ac0/app/actions/app_restart.rb#L18-L23). This in turn calls [`Diego::Runner#stop`](https://github.com/cloudfoundry/cloud_controller_ng/blob/c5865d92b83cfecae584d852a379783602eb9ac0/app/actions/process_restart.rb#L19), [`Diego::Messenger#send_stop_app_request`](https://github.com/cloudfoundry/cloud_controller_ng/blob/c5865d92b83cfecae584d852a379783602eb9ac0/lib/cloud_controller/diego/runner.rb#L33), and then [`Diego::BbsAppsClient#stop_app`](https://github.com/cloudfoundry/cloud_controller_ng/blob/c5865d92b83cfecae584d852a379783602eb9ac0/lib/cloud_controller/diego/messenger.rb#L42), which deletes the LRP. It then goes through a similar call stack to create a new LRP for the process. 

One interesting eccentricity of bypassing the `ProcessObserver` is that the `updated_at` [timestamps won't match](https://github.com/cloudfoundry/cloud_controller_ng/blob/c5865d92b83cfecae584d852a379783602eb9ac0/app/actions/process_restart.rb#L12-L16) between the process and the LRP, so the clock will come through and do an unnecessary, albeit harmless, update on the LRP.

## Deployments

In the base case, the deployment updater rolls between processes by [updating those process's `instances`](https://github.com/cloudfoundry/cloud_controller_ng/blob/c5865d92b83cfecae584d852a379783602eb9ac0/lib/cloud_controller/deployment_updater/updater.rb#L86-L87). This then filters through the `ProcessObserver` to the runtime as described above. Thus deployments do not act meaningfully differently than scaling individual processes via the API.

### Non-Web Processes

The one case where deployments reach directly to the runtime is essentially the same as `AppRestart` described above. For non-`web` process types, the deployment updater [calls `ProcessRestart`](https://github.com/cloudfoundry/cloud_controller_ng/blob/c5865d92b83cfecae584d852a379783602eb9ac0/lib/cloud_controller/deployment_updater/updater.rb#L150-L159), which then follows the steps described above.

# Summary

Here is a flow chart summarizing what happens when updating a process:

![Process update flowchart](https://i.imgur.com/TX6Bvbj.jpg)
