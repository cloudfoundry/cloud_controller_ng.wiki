1. Controllers call BuildCreate
1. [BuildCreate action](https://github.com/cloudfoundry/cloud_controller_ng/blob/33ac98d965cab782591e23aa1f12bd4cab777415/app/actions/build_create.rb#L71)

* Calculates `staging_details` 
* Calls the Stager with the `staging_details`
1. [Stager](https://github.com/cloudfoundry/cloud_controller_ng/blob/33ac98d965cab782591e23aa1f12bd4cab777415/lib/cloud_controller/diego/stager.rb#L9)
* Calls the Messenger with `staging_details`
