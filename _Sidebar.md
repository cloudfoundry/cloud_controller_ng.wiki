* [[Home]]
* Pipelines
  * [[Pipelines]]
  * [[Fixing expired certs in CI environments (director AND cf deployment)]]
  * [[Cleaning up a full Bosh director]]
* Contributing
  * [[Tips and Tricks]]
  * [Cloud Controller API v3 Style Guide](https://github.com/cloudfoundry/cloud_controller_ng/blob/main/docs/v3_style_guide.md)
  * Playbooks
    * [[CAPI Migration Style Guide]]
    * [[How to Convert a V2 Endpoint to a V3 Endpoint]]
    * [[Introducing a New Required Property to Cloud Controller's Bosh Spec without Breaking Deployments]]
  * Development configuration
    * [[Configuring local CC to run with an S3 blobstore]]
    * [[Running CC locally against a bosh lite environment]]
    * [[Running MS SQL Server Locally]]
    * [[how to deploy bosh dns to bosh lite]]
    * [[Push without resource matching (or routes, or really anything else)]]
  * Testing
    * [[CAPI Testing Guide]]
    * [[Techniques for Populating CC Database with Large Amounts of Test Data]]
    * [[Service Broker API: making ch ch ch changes]]
    * [[How to Run and Deploy IATs]]
* Architectural Details
  * [[Notes on V3 Architecture]]
  * [[v3 asynchronous endpoint flow]]
  * [[V2 API Design Notes]]
  * [[How logging works]]
  * [[Cloud Controller Background Jobs (Delayed Jobs)]]
  * Workflows
    * [[When and How CC Updates the Runtime]]
    * [[How we pick stack and buildpacks for staging]]
    * [Stack upgrades & ProcessSync: What happens if apps use a stack the platform no longer supports?](https://github.com/cloudfoundry/cloud_controller_ng/wiki/Stack-upgrades-&-ProcessSync:-What-happens-if-apps-use-a-stack-the-platform-no-longer-supports%3F)
* CC Resources
  * Apps
    * [[How to restage an app directly using V3 APIs (with examples)]]
    * [[How to Create an App Using V3 of the CC API]]
  * [[Audit Events]]
  * Deployments
    * [[Fun with Revisions]]
    * [[Fun with Deployments and Zero Downtime (ZDT)]]
  * Labels
    * [[Labeling Cloud Foundry API resources with a git SHA]]
    * [[Label terminology]]
  * Services
    * [SAPI handover document](https://docs.google.com/document/d/1sRZOFOFXEQQjqQpSQe3clzt9zHY94M61vuC45DEgZ4A/edit?usp=sharing)
    * [[So you want a broker with volume mounts?]]
    * [[How to Make a Shareable Service Instance]]
  * Sidecars
    * [[Getting Started With Cloud Foundry Sidecars Tutorial]]
* Dependencies
  * [[Updating Ruby Package in CAPI Release]]
  * [[Updating our ruby protobuf models for BBS]]
  * [[What is EventMachine and how we are using it]]
  * [[Dependancy Overview (WIP)]]
* Troubleshooting
  * [[Ruby Console Script to Find Fields that Cannot Be Decrypted]]
  * [[Logging database queries in unit tests]]
  * [[Inspecting blobstore cc resources and cc packages(webdav)]]
  * [[How to Use USR1 Trap for Diagnostics]]
  * [[How to Perf: Finding and Fixing Bottlenecks]]
  * [[How to get access to mysql database]]
  * [How To Get a Ruby Heap Dumps & GC Stats from CC](https://github.com/cloudfoundry/cloud_controller_ng/wiki/How-To-Get-a-Ruby-Heap-Dumps-&-GC-Stats-from-CC)
  * [[How to curl v4 internal endpoints with mtls]]
  * [[How to access Bosh Director console and restore an outdated Cloud Config]]
  * [[Analyzing Cloud Controller's NGINX logs using the toplogs script]]
* k8s
  * [[GKE K8s tutorial]]
  * [bbl&cfcr k8s walkthrough](https://github.com/cloudfoundry/cloud_controller_ng/wiki/bbl&cfcr-k8s-walkthrough)


* Archive
  * [[Feedback "Fiesta"]]