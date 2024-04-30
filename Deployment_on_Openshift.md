Deploying on OpenShift allows you to manage the deployment from your own computer

> [!NOTE]
> This procedure will require you to be in CERN's network, or to have tunneled your CERN traffic through `lxtunnel`. To do so, you can use `sshuttle`. Instructions [here](https://abpcomputing.web.cern.ch/guides/sshtunnel/).

## Requirements

- Docker image for the frontend, pushed to [cms-dqmdc/runregistry-frontend](https://registry.cern.ch/harbor/projects/3657/repositories/runregistry-frontend) 
- Docker image for the backend, pushed to [cms-dqmdc/runregistry-backend](https://registry.cern.ch/harbor/projects/3657/repositories/runregistry-backend)
- The `oc` (Openshift commandline) tool. Instructions on how to download it on your computer can be found [here](https://paas.docs.cern.ch/1._Getting_Started/5-installing-cli/).

## Overview

The main functionality of Run Registry runs in two containers: `runregistry-backend` and `runregistry-frontend`.

The main route to the application is managed by an nginx server, which is accompanied by an [`oauth2-proxy`](https://github.com/oauth2-proxy/oauth2-proxy), for authenticating. 

The backend requires a `redis` instance, for managing the queues for the JSON creation.

An rough overview of the services and their interactions can be seen below:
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
    redis(Redis)
end

nginx <-->|/auth| sso
nginx <-->|/api| be 
nginx <-->|/*| fe
be <--> redis
```

## 