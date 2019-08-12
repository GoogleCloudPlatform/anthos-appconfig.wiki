# Install - CRD (plus demos)

## Prerequisites

* Anthos Subscription (to use Anthos Configuration Management - (ACM)[https://cloud.google.com/anthos-config-management/]

* GCP Project


## Setup Environment

* define environment variables used by the installer script(s)
* [x] only if using scripts to create the cluster and environment

|Cluster|Environment Variable|Description|Sample Value|
||:---|:---|:---|
||PROJECT_NAME|GCP Project Name|my-project-name|
|x|ZONE|Zone for Cluster|us-central1-a|
|x|REGION|Region for Cluster (and NAT if needed)|us-central1-a|
|x|CLUSTER_NAME|Cluster Name|my-cluster|
||RELEASE_NAME|Application Config CRD Release|v0.4.0|


### Create Cluster Notes
* Managed Istio (make sure )

```bash
  --addons <additional addons>, Istio --istio-config=auth=MTLS_STRICT
```



#### Create Cluster Sample (private cluster of course)

<details>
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
