Using `AppApplyManifest` as an example:

### Controller flow
(Follow along in [`app_manifests_controller.rb`](https://github.com/cloudfoundry/cloud_controller_ng/blob/53ab6aa0f1071e2e584113eae60ff3929fd01711/app/controllers/v3/app_manifests_controller.rb#L14))

1. hit endpoint `/apply_manifest`
1. construct message from request values
1. validations on message
1. fetch models required —> the resource, app, and others (space, org)
1. raise errors if the resource is not found or if user is not authorized
1. initialize the action we want
1. initialize the job we want with the action, message, and any other necessary parameters
1. record an audit event
1. enqueue the job
    * this enqueues it in the `Delayed::Job` table, possibly with a timeout, run by the worker process on the scheduler VM —> in contrast to jobs run inline/immediately, which would be run on the worker processes on the API VM
1. build the url using the job guid and return that to the user

### Action flow
(Follow along in [`app_apply_manifest.rb`](https://github.com/cloudfoundry/cloud_controller_ng/blob/53ab6aa0f1071e2e584113eae60ff3929fd01711/app/actions/app_apply_manifest.rb#L18))

1. load the model needed from the db - `App`, in this case
1. apply side effects - apply all process updates and scales
1. update the model - `AppUpdate.update`
    - go into a transaction
    - update the resource
    - save
    - record event as necessary
1. apply any changes to associated models, eg.
    - patch environment variables
    - create service bindings if there are services on the message
1. return the modified model