# Getting Started With Cloud Foundry Sidecars

## What are sidecars?
As mentioned in the [documentation](http://v3-apidocs.cloudfoundry.org), sidecars are additional dependent processes that are run in the same container as the main app process. For example, you might want to include an APM agent or proxy sidecar process alongside your app. 

Some benefits to  allows resource sharing between the processes, a shared filesystem, faster interprocess communication.

## How do they work in Cloud Foundry
* Multiple processes in one LRP/App Instance container
* Separate health-checking by Diego for each process
* (currently) shared resource constraints

<PUT A DIAGRAM>

## Tutorial Portion
* Show golang "config server" sidecar
* Copy it into "dora" app that reads from it
* Push and configure via app manifest 