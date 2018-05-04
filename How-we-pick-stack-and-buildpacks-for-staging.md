### 1. Controllers call BuildCreate
### 1. [BuildCreate action](https://github.com/cloudfoundry/cloud_controller_ng/blob/33ac98d965cab782591e23aa1f12bd4cab777415/app/actions/build_create.rb#L71)

* Calculates `staging_details` from the package and lifecycle, although this has a lot of other information(memory, disk, environment variables, etc). Does not contain buildpacks or stack.
* Calls the Stager with the `staging_details`
### 1. [Stager](https://github.com/cloudfoundry/cloud_controller_ng/blob/33ac98d965cab782591e23aa1f12bd4cab777415/lib/cloud_controller/diego/stager.rb#L9)
* Calls the Messenger with `staging_details`
### 1. [Messenger](https://github.com/cloudfoundry/cloud_controller_ng/blob/3aaa4db0ad696adee94c47cddfbea387dac10e00/lib/cloud_controller/diego/messenger.rb#L16-L17)
* Creates a task definition using the TaskRecipeBuilder and `staging_details` and passes off to BbsStagerClient
### 1. [TaskRecipeBuilder](https://github.com/cloudfoundry/cloud_controller_ng/blob/3aaa4db0ad696adee94c47cddfbea387dac10e00/lib/cloud_controller/diego/task_recipe_builder.rb#L50)
* Defines all the fields to pass to Diego
* The stack is called `root_fs`
* Buildpacks are passed in the `action`
