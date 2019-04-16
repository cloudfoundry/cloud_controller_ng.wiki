# Getting Started With Cloud Foundry Sidecars

## What are sidecars?
As mentioned in the [documentation](http://v3-apidocs.cloudfoundry.org), sidecars are additional dependent processes that are run in the same container as the main app process. For example, you might want to include an APM agent or proxy sidecar process alongside your app. Since sidecar processes are included in the same container, this allows resource sharing between the processes, a shared filesystem, and faster interprocess communication.

## How do they work in Cloud Foundry
* Multiple processes in one LRP/App Instance container
* Separate health-checking by Diego for each process
* (currently) shared resource constraints

<PUT A DIAGRAM>

## Pushing an app with a sidecar
To demonstrate this pattern, let's consider a simple Ruby app that talks to configuration-service via a separate Golang binary called `config-server`. The `config-server` binary provides applications with their required configuration over its `/config` endpoint and only accepts connections over localhost. Since consuming applications need to talk to the `config-server` over localhost, it needs to be colocated with them in the same container. This makes the `config-server` process a prime sidecar candidate.



* Show golang "config server" sidecar
* Copy it into "dora" app that reads from it
* Push and configure via app manifest 

## Additional resources
* [Cloud Foundry API documentation](http://v3-apidocs.cloudfoundry.org/version/release-candidate/#sidecars)
* A detailed explanation of the [sidecar pattern](https://docs.microsoft.com/en-us/azure/architecture/patterns/sidecar) from Microsoft 