Deploying on OpenShift allows you to manage the deployment from your own computer

> [!NOTE]
> This procedure will require you to be in CERN's network, or to have tunneled your CERN traffic through `lxtunnel`. To do so, you can use `sshuttle`. Instructions [here](https://abpcomputing.web.cern.ch/guides/sshtunnel/).

## Requirements

- `docker` installed on your computer or on LXPLUS, in order to build the docker images:
  - The frontend is pushed to [cms-dqmdc/runregistry-frontend](https://registry.cern.ch/harbor/projects/3657/repositories/runregistry-frontend) 
  - The backend is pushed to [cms-dqmdc/runregistry-backend](https://registry.cern.ch/harbor/projects/3657/repositories/runregistry-backend)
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

## Procedure

### Creating a new Web Service

1. Head over to [CERN's Web Services Portal](https://webservices-portal.web.cern.ch/) and create a new PaaS Project:

![image](https://github.com/cms-DQM/runregistry/assets/8612771/87e15556-68c8-4d95-9f57-a4c9488a4dad)

![image](https://github.com/cms-DQM/runregistry/assets/8612771/ce95f053-1d93-4e5f-9d92-d33913cd3e18)

The project should now have been created, and you can manage it using the `oc` utility, and [the PaaS website](https://paas.cern.ch).

### Add Redis

1. Open and select your project on PaaS.

![image](https://github.com/cms-DQM/runregistry/assets/8612771/a29975b0-309d-4709-bbfe-630f5697a9de)

2. Navigate to `Developer` > `Topology`
3. Right click in the empty space and `Add to Project` > `From Catalog`.

![image](https://github.com/cms-DQM/runregistry/assets/8612771/6b4af1d5-59a3-4627-9e1f-d5487861cdb3)

4. Select `Redis`, and click `Instantiate Template`.

![image](https://github.com/cms-DQM/runregistry/assets/8612771/91909e08-6a58-45b0-a7ed-e068703ae5f2)

5. Leave all fields to the default values, but select version `5-el8` (the newer version do not seem to work properly):

![image](https://github.com/cms-DQM/runregistry/assets/8612771/e7c13f1d-8ee5-481e-9599-763b7ffc3530)

> [!NOTE]
> This procedure also creates a secret to connect to the Redis instance. You can find it under `Administrator` > `Workloads` > `Secrets` > `redis`

### Add the SSO Proxy

1. Open and select your project on PaaS.
2. Navigate to `Developer` > `Topology`
3. Right click in the empty space and `Add to Project` > `Helm Charts`.
4. Select `Cern Auth Proxy` and `Create`.

![image](https://github.com/cms-DQM/runregistry/assets/8612771/dce05405-0d9d-4f0a-a345-676515e0ef6f)

5. In the `Create Helm Release` form, select the latest `Chart version`.
6. Then select `YAML view` and paste the contents of the `deployment/prod/sso_proxy_helmchart.yaml`
7. Click on `Create`.

### Build and push the docker images

1. Clone this repository to your computer.
2. Go to [CERN image registry](https://registry.cern.ch) and click on your profile > `User profile`:

![image](https://github.com/cms-DQM/runregistry/assets/8612771/efb0a07f-51b1-4020-9a6e-9bafaf7288fb)

3. Copy the `CLI secret`:

![image](https://github.com/cms-DQM/runregistry/assets/8612771/4a2befae-66ca-4a78-a6c0-181c46d408ce)

4. On your computer, run:

```bash
docker login registry.cern.ch
```
Use your CERN account name and the CLI secret you copied.

5. Build and push the backend image:

```bash 
cd runregistry_backend
sudo docker build -t registry.cern.ch/cms-dqmdc/runregistry-backend . --network=host
sudo docker push registry.cern.ch/cms-dqmdc/runregistry-backend
```

6. Build and push the frontend image:

```bash 
cd runregistry_frontend
sudo docker build -t registry.cern.ch/cms-dqmdc/runregistry-frontend . --network=host
sudo docker push registry.cern.ch/cms-dqmdc/runregistry-frontend
```