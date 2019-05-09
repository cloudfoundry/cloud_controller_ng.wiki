This document covers the engineering work for converting a v2 api endpoint to a v3 endpoint. Check out the [V3 API Styleguide](https://github.com/cloudfoundry/cc-api-v3-style-guide) for more information about the API design of v3.

## V2 Architecture
Generally one will find logic pertaining to a particular v2 endpoint in these places:
1. Access Classes (Allowy): [app/access](https://github.com/cloudfoundry/cloud_controller_ng/tree/master/app/access)
1. _Sometimes_ Actions: [app/actions/v2](https://github.com/cloudfoundry/cloud_controller_ng/tree/master/app/actions/v2)
1. Controllers (RestController::ModelController): [app/controllers/runtime](https://github.com/cloudfoundry/cloud_controller_ng/tree/master/app/controllers/runtime)
1. Models (Sequel): [app/models](https://github.com/cloudfoundry/cloud_controller_ng/tree/master/app/models)
1. _Sometimes_ Presenters: [app/presenters/v2](https://github.com/cloudfoundry/cloud_controller_ng/tree/master/app/presenters/v2)

## V3 Architecture
To v3-ify this same logic, generally we must implement this logic to these places:
1. Actions: [app/actions](https://github.com/cloudfoundry/cloud_controller_ng/tree/master/app/actions)
1. Controllers (Rails ActionController): [app/controllers/v3](https://github.com/cloudfoundry/cloud_controller_ng/tree/master/app/controllers/v3)
1. Fetchers: [app/fetchers](https://github.com/cloudfoundry/cloud_controller_ng/tree/master/app/fetchers)
1. Messages (Rails ActiveModel): [app/messages](https://github.com/cloudfoundry/cloud_controller_ng/tree/master/app/messages)
1. Models (Sequel): [app/models](https://github.com/cloudfoundry/cloud_controller_ng/tree/master/app/models)
1. Presenters: [app/presenters/v3](https://github.com/cloudfoundry/cloud_controller_ng/tree/master/app/presenters/v3)

See a more in-depth discussion of v3 architecture [here](https://github.com/cloudfoundry/cloud_controller_ng/wiki/Notes-on-V3-Architecture).

## Conversion
Converting a given endpoint is sometimes more of an art than a science, but here is a rough algorithm:
1. Move access logic from the access classes to controllers (collaborating with `permission_queryer`)
1. Move business logic from the access classes to actions
1. If they exist, keep using the v2 actions or translate them to v3 actions as appropriate
1. Translate the v2 controllers to v3 controllers. Move business logic to actions. Move any complex query logic to fetchers. Move presentation logic to presenters.
1. Keep the models. Move validations that don't require database access to messages. Move business logic to actions. Move presentation logic to presenters. Move queries to fetchers. Because models are shared between v2 and v3, there will often be duplication between models and v3 messages/actions/presenters/fetchers.
1. Move any presentation logic you want to preserve from v2 presenters to v3 presenter. 