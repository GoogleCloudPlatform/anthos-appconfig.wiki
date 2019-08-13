# Install - CRD (plus demos)

## Prerequisites

* Anthos Subscription (to use Anthos Configuration Management - (ACM)[https://cloud.google.com/anthos-config-management/]

* GCP Project


## Setup Environment

+ define environment variables used by the installer script(s)
  - [x] only if using scripts to create the cluster and environment
  - [r] only if using scripts to create the cluster and environment

|Use|Environment Variable|Description|Sample Value|
|:----|:---|:---|:---|
|r|PROJECT_NAME|GCP Project Name|my-project-name|
|x|ZONE|Zone for Cluster|us-central1-a|
|x|REGION|Region for Cluster (and NAT if needed)|us-central1-a|
|x|CLUSTER_NAME|Cluster Name|my-cluster|
|r|RELEASE_NAME|Application Config CRD Release|v0.4.0|


<Bold>Make sure you enable billing in your project</Bold>

### Enable Services

gcloud services enable compute.googleapis.com --project "$PROJECT_NAME" --quiet
gcloud services enable container.googleapis.com  --project "$PROJECT_NAME" --quiet
gcloud services enable sourcerepo.googleapis.com --project "$PROJECT_NAME" --quiet
gcloud services enable monitoring.googleapis.com --project "$PROJECT_NAME" --quiet
gcloud services enable logging.googleapis.com --project "$PROJECT_NAME" --quiet
gcloud services enable pubsub.googleapis.com --project "$PROJECT_NAME" --quiet

### Create Cluster Notes
* Managed Istio (make sure )

```bash
  --addons <additional addons>, Istio --istio-config=auth=MTLS_STRICT
```



#### Create Cluster Sample (private cluster of course)

<details>Click Me
<p>

```bash
gcloud beta container --project "${PROJECT_NAME}" \
  clusters create "${CLUSTER_NAME}" \
  --disk-size "500" \
  --disk-type "pd-standard" \
  --enable-autorepair \
  --enable-cloud-logging \
  --enable-cloud-monitoring \
  --enable-ip-alias \
  --enable-master-authorized-networks \
  --enable-network-policy \
  --enable-private-nodes \
  --enable-stackdriver-kubernetes \
  --image-type "COS" \
  --machine-type "n1-standard-4" \
  --master-ipv4-cidr "172.30.0.0/28" \
  --metadata disable-legacy-endpoints=true \
  --no-enable-autoupgrade \
  --no-enable-basic-auth \
  --no-issue-client-certificate \
  --num-nodes "3" \
  --network "projects/${PROJECT_NAME}/global/networks/default" \
  --subnetwork "projects/${PROJECT_NAME}/regions/${REGION}/subnetworks/default" \
  --zone "${ZONE}"

```
</details>


### Enable kubectl access

* Regional should use region or location
* If private make sure you have enabled and allowed your IP to the cluster via "master-authorized-networks"
* If you are using cloud source repositories and private, need a NAT

```bash


gcloud container clusters get-credentials --zone $ZONE $CLUSTER_NAME  --project $PROJECT_NAME

gcloud container clusters update $CLUSTER_NAME \
  --enable-master-authorized-networks \
  --master-authorized-networks x.x.x.x/x --zone $ZONE --project $PROJECT_NAME


kubectl create clusterrolebinding cluster-admin-binding \
  --clusterrole cluster-admin \
  --user $(gcloud config get-value core/account)

```

#### GKE On Prem (skip still in Testing)

```bash
cp <user-cluster-kubeconfig> crd-kubeconfig
export KUBECONFIG=crd-kubeconfig
kubectl config rename-context cluster <tbd>
```
TBD

### Install CRD Setup Helper

```bash
curl -Lo crd-setup-helper.sh \
https://storage.googleapis.com/anthos-appconfig_public/install/scripts/${RELEASE_NAME}/crd-setup-helper.sh
curl -Lo vault-setup-helper-vault-gcp-sa.sh \
https://storage.googleapis.com/anthos-appconfig_public/install/scripts/${RELEASE_NAME}/vault-setup-helper-vault-gcp-sa.sh
curl -Lo uc-secrets-vault-k8s-vault-roles-policy.sh \
https://storage.googleapis.com/anthos-appconfig_public/install/scripts/${RELEASE_NAME}/uc-secrets-vault-k8s-vault-roles-policy.sh

```

* Provide istio version (we are using 1.1.x the latest to default)
* Mac Only 
  - Might not have checksum util (answer y), sha256sum command not found; skip checksum validation? (y/N)y

### Create repo for ACM

- Need a compatible repo created and cloned in your environment 
  + [GCP docs here](https://cloud.google.com/anthos-config-management/docs/how-to/installing#git-creds-secret)
- Use the 

### Deploy ACM Operator/Setup Repo for Cluster

* If want a new repo created, add the -c option in from of the repo
```bash
bash crd-setup-helper.sh install
bash crd-setup-helper.sh init-repo </path/to/repo>

```

* Optional create a Cloud Source Repository (if don't have your own repository)
```bash
bash crd-setup-helper.sh init-repo -c </path/to/repo>
```

* Complete Setup (SSH Keys)

Follow instructions of some environment specifics
 


### Verify Operator

```bash
bash crd-setup-helper.sh status
 
kubectl logs -n kube-system \
  $(kubectl get pod -n kube-system --selector="k8s-app=config-management-operator" --output jsonpath='{.items[0].metadata.name}')
kubectl logs -n config-management-system \
  $(kubectl get pod -n config-management-system --selector="app=git-importer" --output jsonpath='{.items[0].metadata.name}')  --all-containers

```

```bash
config-management-crds: config-management-crds(status): 8
OK
config-management-operator: config-management-operator(status): 1
OK

COMPONENT     LAST_UPDATE           TOKEN
source        -                     fe08a6725ceeaa7ac27968220e5b550a25dd173e
git_importer  2019-08-12T19:05:55Z  fe08a6725ceeaa7ac27968220e5b550a25dd173e
git_syncer    2019-08-12T19:05:57Z  fe08a6725ceeaa7ac27968220e5b550a25dd173e
```


https://cloud.google.com/anthos-config-management/docs/how-to/installing#configuring-config-management-operator

Verify ACM Operator - https://cloud.google.com/anthos-config-management/docs/how-to/installing#verify


```bash
kubectl get ns

```

```bash
NAME                       STATUS   AGE
appconfigmgrv2-system      Active   49s
config-management-system   Active   16m
default                    Active   23m
gatekeeper-system          Active   15m
istio-system               Active   15m
kube-public                Active   23m
kube-system                Active   23m
```
Congratulations you can now use that.  We have some demos to illustrate the ability. 
 
see [Install Use Cases](https://github.com/GoogleCloudPlatform/anthos-appconfig/wiki/CRD-Examples-Demo)
