### Controllers call BuildCreate

### [BuildCreate action](https://github.com/cloudfoundry/cloud_controller_ng/blob/33ac98d965cab782591e23aa1f12bd4cab777415/app/actions/build_create.rb#L71)

* Calculates `staging_details` from the package and lifecycle, although this has a lot of other information(memory, disk, environment variables, etc). Does not contain buildpacks or stack.
* Calls the Stager with the `staging_details`

### [Stager](https://github.com/cloudfoundry/cloud_controller_ng/blob/33ac98d965cab782591e23aa1f12bd4cab777415/lib/cloud_controller/diego/stager.rb#L9)
* Responsibility (once was to hold Diego staging logic vs DEA staging logic?)
* Calls the Messenger with `staging_details`

### [Messenger](https://github.com/cloudfoundry/cloud_controller_ng/blob/3aaa4db0ad696adee94c47cddfbea387dac10e00/lib/cloud_controller/diego/messenger.rb#L16-L17)
* Creates a task definition using the TaskRecipeBuilder and `staging_details` and passes off to BbsStagerClient

### [TaskRecipeBuilder](https://github.com/cloudfoundry/cloud_controller_ng/blob/3aaa4db0ad696adee94c47cddfbea387dac10e00/lib/cloud_controller/diego/task_recipe_builder.rb#L50)
* Responsibility: Defines all the fields to pass to Diego
* The stack is called `root_fs`
* Buildpacks are passed in the `action`
* These two fields are calculated using the LifecycleProtocol

### [LifecycleProtocol]
(https://github.com/cloudfoundry/cloud_controller_ng/blob/33ac98d965cab782591e23aa1f12bd4cab777415/lib/cloud_controller/diego/lifecycle_protocol.rb#L5)
* Responsibility: Separate Docker from Buildpacks

### [BuildpacksLifecycleProtocol](https://github.com/cloudfoundry/cloud_controller_ng/blob/33ac98d965cab782591e23aa1f12bd4cab777415/lib/cloud_controller/diego/buildpack/lifecycle_protocol.rb#L29-L30)
* Responsibility:
* The stack comes from `staging_details`
* The buildpacks are calculated using `staging_details` and BuildpackEntryGenerator

### [BuildpackEntryGenerator](https://github.com/cloudfoundry/cloud_controller_ng/blob/33ac98d965cab782591e23aa1f12bd4cab777415/lib/cloud_controller/diego/buildpack/buildpack_entry_generator.rb#L10-L21)
* Handles user-specified buildpacks vs autodetection
* For autodetection, return all the admin buildpacks.
* For user-defined buildpacks, adds `skip_detect` field and return those.


