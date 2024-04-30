Deploying on OpenShift allows you to manage the deployment from your own computer

> [!NOTE]
> This procedure will require you to be in CERN's network, or to have tunneled your CERN traffic through `lxtunnel`. To do so, you can use `sshuttle`. Instructions [here](https://abpcomputing.web.cern.ch/guides/sshtunnel/).

## Requirements

- `docker` installed on your computer or on LXPLUS, in order to build the docker images:
  - The frontend is pushed to [cms-dqmdc/runregistry-frontend](https://registry.cern.ch/harbor/projects/3657/repositories/runregistry-frontend) 
  - The backend is pushed to [cms-dqmdc/runregistry-backend](https://registry.cern.ch/harbor/projects/3657/repositories/runregistry-backend)
- The `oc` (Openshift commandline) tool. Instructions on how to download it on your computer can be found [here](https://paas.docs.cern.ch/1._Getting_Started/5-installing-cli/).

## Overview

The main functionality of Run Registry runs in two containers: `runregistry-backend` and `runregistry-frontend`. Those containers are built locally and pushed to CERN's image registry (`registry.cern.ch`).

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

## Procedure for the first deployment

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

### Import the images to your project

1. Go to PaaS and copy the login command:

![image](https://github.com/cms-DQM/runregistry/assets/8612771/9f915c06-d2e4-444f-accb-d3f43d5c7146)

2. Run the command you copied in a terminal on your computer (requires `oc`).
3. Select your PaaS project by name

```bash
oc project <your project name>
```

4. Import the two docker images you uploaded:

```bash
oc import-image runregistry-backend --from=registry.cern.ch/cms-dqmdc/runregistry-backend --confirm
oc import-image runregistry-frontend --from=registry.cern.ch/cms-dqmdc/runregistry-frontend --confirm
```

### Deploy the secrets

Three secrets are required for the deployment:
- The `runregistry-backend-secret`, for configuring the backend,
- The `runregistry-frontend-secret`, for configuring the frontend and
- The `grid-cert-secret`, for storing a grid certificate, used for accessing DQMGUI.

The secret files supplied in this repository (`deployment/prod/secrets`) are empty by default, and you will have to fill them by hand (or script) during this step. If you're going to change the files directly, you will have to encode the values with `base64` (e.g. `echo <my secret value> -n | base64`). Else, you can leave them empty, and change the values from the PaaS website.

1. Apply the secrets:

```bash
oc apply -f deployment/prod/secrets
```

2. Verify that the secrets were applied by going to the PaaS website and navigating to `Administrator` > `Workloads` > `Secrets`. They should all have keys but no values listed, when selecting a secret and clicking `Actions` > `Edit Secret`.

![image](https://github.com/cms-DQM/runregistry/assets/8612771/79ad6eb3-ebad-4b99-99c1-f994ed65f4fa)

![image](https://github.com/cms-DQM/runregistry/assets/8612771/29378d23-bb8b-4be2-a25b-1e98e19ebf41)

2. Edit the secrets. Modify the values as follows, and then click `Save`:
  * Backend

| Key | Description | 
| --- | ----------- |
| `DB_HOSTNAME` | Database hostname | 
| `DB_USERNAME` | Database username |
| `DB_PASSWORD` | Database password | 
| `DB_NAME` | The name of the database to use in `DB_HOSTNAME` | 
| `DB_PORT` | Database port, namely the one for the DBoD instance used for Run Registry | 
| `REDIS_HOST` | The name of the Redis you deployed earlier. It should be `redis`. | 
| `REDIS_PORT` | The port of the Redis you deployed earlier. It should be `6379` by default. | 
| `ENV` | Selects a preset of configuration values found in [`config.js`](https://github.com/cms-DQM/runregistry/blob/master/runregistry_backend/config/config.js). Put `prod_kubernetes` for production. | 
| `NODE_ENV` | Put `production`. | 

  * Frontend 

| Key | Description | 
| --- | ----------- |
| `ENV` | Selects a preset of configuration values found in [`config.js`](https://github.com/cms-DQM/runregistry/blob/master/runregistry_frontend/config/config.js). Put `kubernetes` for production. | 
| `NODE_ENV` | Put `production`. | 

  * Grid certificate

| Key | Description | 
| --- | ----------- |
| `usercert.pem` | Paste the contents of a valid `usercert.pem` file. | 
| `userkey.pem` | Paste the contents of a valid `userkey.pem` file. | 

### Deploy the `ConfigMap`s

```bash
oc apply -f deployment/prod/configmaps
```

### Deploy the actual `Deployment`s

```bash
oc apply -f deployment/prod/deployments
```

### Deploy the `Service`s

```bash
oc apply -f deployment/prod/services
```

### Deploy the `Route`s

```bash
oc apply -f deployment/prod/routes.yaml
```

### Restart if needed

```bash
oc rollout restart deployment/nginx
oc rollout restart deployment/runregistry-backend
oc rollout restart deployment/runregistry-frontend
```

### Update the application permissions

1. Navigate to [CERN's Application Portal](https://application-portal.web.cern.ch/)
2. Find the registration for your application. Its name should be something like `webframeworks-paas-<your application name>`.
3. Click ![image](https://github.com/cms-DQM/runregistry/assets/8612771/b27c9cce-79dd-4cc9-9046-d20071ffdb67)
4. For each e-group that has special permissions on Run Registry you will have to add, by hand, an entry:

![image](https://github.com/cms-DQM/runregistry/assets/8612771/a123cf98-ef6d-4362-bcb8-2a438afc6bf9)

![image](https://github.com/cms-DQM/runregistry/assets/8612771/80f42006-f307-43e3-afc6-2b0eae64c9dd)

![image](https://github.com/cms-DQM/runregistry/assets/8612771/4ef61fe9-57c2-458a-bb98-46d8e2c38757)

![image](https://github.com/cms-DQM/runregistry/assets/8612771/631bb51b-4e18-430a-af7e-3253a502adbf)

The e-groups needed are:
| E-group name | 
| ------------ | 
| `cms-dqm-runregistry-online-shifters` |
| `cms-dqm-runregistry-admins-ctpps` |
| `cms-dqm-runregistry-experts` |
| `cms-dqm-runregistry-data-certification` |
| `cms-shiftlist_shifters_dqm_p5` | 
| `cms-dqm-runregistry-admins-Castor` |
| `cms-dqm-runregistry-admins-csc` | 
| `cms-dqm-runregistry-admins-dt` |
| `cms-dqm-runregistry-admins-ecal` |
| `cms-dqm-runregistry-admins-egamma` |
| `cms-dqm-runregistry-admins-gem` | 
| `cms-dqm-runregistry-admins-hcal` |
| `cms-dqm-runregistry-admins-hlt` |
| `cms-dqm-runregistry-admins-jme` | 
| `cms-dqm-runregistry-admins-l1t` |
| `cms-dqm-runregistry-admins-lum` | 
| `cms-dqm-runregistry-admins-muo` |
| `cms-dqm-runregistry-admins-rpc` |
| `cms-dqm-runregistry-admins-tau` |
| `cms-dqm-runregistry-admins-tracker` |
| `cms-dqm-runregistry-offline-tracker-shifters` |
| `cms-dqm-oncall` |
| `cms-dqm-runregistry-offline-btag-certifiers` |
| `cms-dqm-runregistry-offline-csc-certifiers` | 
| `cms-dqm-runregistry-offline-castor-certifiers` |
| `cms-dqm-runregistry-offline-dt-certifiers` |
| `cms-dqm-runregistry-offline-ecal-certifiers` |
| `cms-dqm-runregistry-offline-egamma-certifiers` | 
| `cms-dqm-runregistry-offline-hcal-certifiers` | 
| `cms-dqm-runregistry-offline-hlt-certifiers` | 
| `cms-dqm-runregistry-offline-l1t-certifiers` | 
| `cms-dqm-runregistry-offline-lum-certifiers` |
| `cms-dqm-runregistry-offline-muo-certifiers` | 
| `cms-dqm-runregistry-offline-rpc-certifiers` | 
| `cms-dqm-runregistry-offline-tracker-certifiers` | 
| `cms-dqm-runregistry-offline-tau-certifiers` | 
| `cms-dqm-runregistry-offline-jme-certifiers` | 
| `cms-dqm-runregistry-offline-ctpps-certifiers` |
| `cms-dqm-runregistry-offline-gem-certifiers` |

## Redeploying

Once the first deployment is complete, and assuming you only want to modify the docker images, you will only need to re-run the following steps:

1. Rebuild and push the docker images to `registry.cern.ch` ([here](#build-and-push-the-docker-images)).
2. Import the images to PaaS again ([here](#import-the-images-to-your-project))
3. Restart the services ([here](#restart-if-needed))
