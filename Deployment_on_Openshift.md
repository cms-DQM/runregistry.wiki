Deploying on OpenShift allows 

## Requirements

- Docker image for the frontend, pushed to `[cms-dqmdc/runregistry-frontend](https://registry.cern.ch/harbor/projects/3657/repositories/runregistry-frontend) 
- Docker image for the backend, pushed to `[cms-dqmdc/runregistry-backend](https://registry.cern.ch/harbor/projects/3657/repositories/runregistry-backend)
- 

An rough overview of the deployment can be seen below:
```mermaid
graph TD;

subgraph Openshift
    nginx(nginx)
    sso(CERN SSO
    Proxy)
    subgraph RunRegistry
    be(Backend@9500)
    fe(Frontend@7001)
    end
end

nginx <-->|/auth| sso
nginx <-->|/api| be 
nginx <-->|/*| fe
```