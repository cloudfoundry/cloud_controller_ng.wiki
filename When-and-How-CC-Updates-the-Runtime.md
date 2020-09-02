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

## Sync Job

### Manifests

## Restart Action

## Tasks

## Deployments

