## Saving Lifecycle on the App

### [V3AppsController](https://github.com/cloudfoundry/cloud_controller_ng/blob/3aaa4db0ad696adee94c47cddfbea387dac10e00/app/controllers/v3/apps_controller.rb#L62-L65)
* AppLifeCycleProvider chooses docker vs buildpacks [here](https://github.com/cloudfoundry/cloud_controller_ng/blob/173954d8ed2d2b9624d074ba2b277f7bd47c8432/lib/cloud_controller/diego/lifecycles/app_lifecycle_provider.rb#L7-L10)
* Creates an lifecycle (AppBuildpackLifecle) and passes it to AppCreate to be saved in DB.

### [AppBuildpackLifecycle](https://github.com/cloudfoundry/cloud_controller_ng/blob/e240d78925b9dbc32868ab5811ce43e7de7eb900/lib/cloud_controller/diego/lifecycles/app_buildpack_lifecycle.rb#L8-L25)
* Given a message with requested buildpacks, fetches and validates them
* If no stack was requested, [store the default stack on the app](https://github.com/cloudfoundry/cloud_controller_ng/blob/e240d78925b9dbc32868ab5811ce43e7de7eb900/lib/cloud_controller/diego/lifecycles/app_buildpack_lifecycle.rb#L59-L63)

#### [BuildpackLifecycleFetcher](https://github.com/cloudfoundry/cloud_controller_ng/blob/cb6f830b8ec882a17c7be9c652fb457d3ffebdf8/app/fetchers/buildpack_lifecycle_fetcher.rb#L13-L19)
* Finds the stack in DB
* Fetches the requested buildpacks from the DB
* Some buildpacks aren't found in the DB because they are github urls or nonexistent.
* Preserves requested buildpack order
* Allow matching buildpacks on 'nil' unknown stacks and exact stack matches.
* Maps to BuildpackInfos

#### [BuildpackLifecycleDataValidator](https://github.com/cloudfoundry/cloud_controller_ng/blob/63bee2b14507841dbf3181bf83f83597932f7003/lib/cloud_controller/diego/lifecycles/buildpack_lifecycle_data_validator.rb#L13-L18)
* Validates the combination of buildpacks and stacks.

#### [BuildpackInfos](https://github.com/cloudfoundry/cloud_controller_ng/blob/4e850d050bb7af09f279b56ba6c66af63fe2d35c/lib/cloud_controller/diego/lifecycles/buildpack_info.rb#L8-L10)
* Small class
* Primary responsibility is to set `buildpack_url` for git buildpacks

#### Saving in DB
* Lifecycle data is actually saved in `buildpack_lifecycle_data` and `buildpack_lifecycle_buildpacks` tables.
* [BuildpackLifecycleData](https://github.com/cloudfoundry/cloud_controller_ng/blob/master/app/models/runtime/buildpack_lifecycle_data_model.rb) has a buildpack field, but it's for legacy use.
* Normally, BuildpackLifecycleData is linked to either an app or a build & droplet. The buildpack_lifecycle_data has many [BuildpackLifecycleBuildpacks](https://github.com/cloudfoundry/cloud_controller_ng/blob/33ac98d965cab782591e23aa1f12bd4cab777415/app/models/runtime/buildpack_lifecycle_buildpack_model.rb#L22-L30).
* Additional validation on these models.

**End result is that buildpacks and stack get saved on lifecycle on the app in the DB**

## Staging / Creating a build
### [V3BuildsControllers](https://github.com/cloudfoundry/cloud_controller_ng/blob/955b5e1a8454f671fae3f1f7ec8d0455557e666c/app/controllers/v3/builds_controller.rb#L27-L39)
* basic string validation is in [BuildpackLifecycleDataMessage](https://github.com/cloudfoundry/cloud_controller_ng/blob/8b014d41994498b3c01cffacd5bba2f1aebc9287/app/messages/buildpack_lifecycle_data_message.rb)
* LifecycleProvider switches between buildpacks and docker similar to AppLifecycleProvider [here](https://github.com/cloudfoundry/cloud_controller_ng/blob/173954d8ed2d2b9624d074ba2b277f7bd47c8432/lib/cloud_controller/diego/lifecycles/lifecycle_provider.rb#L8-L9)
* Calls Buildcreate with `lifecycle`

### [BuildpackLifecycle](https://github.com/cloudfoundry/cloud_controller_ng/blob/33ac98d965cab782591e23aa1f12bd4cab777415/lib/cloud_controller/diego/lifecycles/buildpack_lifecycle.rb#L13-L15)
* Similar to AppBuildPackLifecycle (creates lifecycle from a message object)
* Key difference: buildpacks and stack can be requested on the message on stage request, or fall back to the what is saved on the app's lifecycle. 

### [BuildCreate action](https://github.com/cloudfoundry/cloud_controller_ng/blob/33ac98d965cab782591e23aa1f12bd4cab777415/app/actions/build_create.rb#L71)

* Calculates `staging_details` from the package (along with memory, disk, environment variables, etc).
* `lifecycle` is nested on the `staging_details`.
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
* These two fields are calculated using the LifecycleProtocol, which then chooses BuildpacksLifecycleProtocol

### [BuildpacksLifecycleProtocol](https://github.com/cloudfoundry/cloud_controller_ng/blob/33ac98d965cab782591e23aa1f12bd4cab777415/lib/cloud_controller/diego/buildpack/lifecycle_protocol.rb#L29-L30)
* Responsibility:
* The stack comes from `staging_details`
* The buildpacks are calculated using `staging_details` and BuildpackEntryGenerator

### [BuildpackEntryGenerator](https://github.com/cloudfoundry/cloud_controller_ng/blob/33ac98d965cab782591e23aa1f12bd4cab777415/lib/cloud_controller/diego/buildpack/buildpack_entry_generator.rb#L10-L21)
* Handles user-specified buildpacks vs autodetection
* For autodetection, return all the admin buildpacks.
* For user-defined buildpacks, adds `skip_detect` field and return those.

### [StagingActionBuilder](https://github.com/cloudfoundry/cloud_controller_ng/blob/eeea28651edf08b9201d48f8adfd84225d4e1f5d/lib/cloud_controller/diego/buildpack/staging_action_builder.rb#L102)
* Translates arguments into download actions and stage action commands 


