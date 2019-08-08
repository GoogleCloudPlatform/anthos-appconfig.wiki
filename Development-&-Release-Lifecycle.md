# Development

## Use Branch off Master
* Prefix with "dev-", to avoid automatic build on push
* Create Pull Request
** Loop
  * Merge with latest from master
  * Submit Build Job with PR/Branch
  * PR Updated with Build and Test Results
* Approval
* Merge PR (trigger master build)
git fetch origin pull/33/head:pr-33 && git checkout pr-33
_**Warning:** Master Build Fails - All Hands on Deck._

# Release

## Review latest SHA's for master
```bash
PARM_SUBS=''
PARM_SUBS="${PARM_SUBS}_BUILDER_VERSION=v2.0.1"
PARM_SUBS="${PARM_SUBS},_BRANCH_NAME=master"
PARM_SUBS="${PARM_SUBS},_REF_PATH=BRANCH_VERSION"
PARM_SUBS="${PARM_SUBS},_POTENTIAL_VERSION=v0.3.1"
gcloud builds submit --config=builder/appconfig-crd/cloudbuild.yaml  \
   builder/appconfig-crd  --project anthos-appconfig --async \
   --substitutions="${PARM_SUBS}"
```

## Dev Branch
```bash

PARM_SUBS=''
PARM_SUBS="${PARM_SUBS}_BUILDER_VERSION=v2.0.1"
PARM_SUBS="${PARM_SUBS},_BRANCH_NAME=bcicen-uc-secrets-vault-134955364-webhook3"
PARM_SUBS="${PARM_SUBS},_REF_PATH=BRANCH_MANUAL"
PARM_SUBS="${PARM_SUBS},_POTENTIAL_VERSION=NOTUSED"
gcloud builds submit --config=builder/appconfig-crd/cloudbuild.yaml  --machine-type=n1-highcpu-8 \
   builder/appconfig-crd  --project anthos-appconfig --async \
   --substitutions="${PARM_SUBS}"

```

```bash
PARM_SUBS=''
PARM_SUBS="${PARM_SUBS}_BRANCH_NAME=bug-137780937-opa-labels"
PARM_SUBS="${PARM_SUBS},_STEPS_X=CLUSTER1"
PARM_SUBS="${PARM_SUBS},_REF_PATH=SHA_MANUAL_RELEASE"
PARM_SUBS="${PARM_SUBS},_POTENTIAL_VERSION=v0.3.1"
#PARM_SUBS="${PARM_SUBS},_INPUT_SHA_LONG=$(git rev-parse --verify HEAD)"
PARM_SUBS="${PARM_SUBS},_INPUT_SHA_LONG=e9e56c53e5487d38d6d1fb7857f3cc7ce4b5f49a"
gcloud builds submit --config=tests/setup/cloudbuild.yaml  \
   tests/setup/jobtemp  --project anthos-appconfig --async  \
   --substitutions="${PARM_SUBS}"
```

```bash
PARM_SUBS=''
PARM_SUBS="${PARM_SUBS}_BRANCH_NAME=bcicen-uc-secrets-vault-134955364-webhook3"
PARM_SUBS="${PARM_SUBS},_STEPS_X=''"
PARM_SUBS="${PARM_SUBS},_REF_PATH=BRANCH_MANUAL"
PARM_SUBS="${PARM_SUBS},_POTENTIAL_VERSION=b-bcicen-uc-secrets-vault-134955364-webhook3"
#PARM_SUBS="${PARM_SUBS},_INPUT_SHA_LONG=$(git rev-parse --verify HEAD)"
PARM_SUBS="${PARM_SUBS},_INPUT_SHA_LONG=DONOTUSETHISPLEASE"
gcloud builds submit --config=tests/setup/cloudbuild.yaml  \
   tests/setup/jobtemp  --project anthos-appconfig --async --machine-type=n1-highcpu-8  \
   --substitutions="${PARM_SUBS}"
```

   

## Cut the latest successful one


## Build Information

https://pantheon.corp.google.com/storage/browser/anthos-appconfig_build_reports/build_test

* Folders
  - Build/(success or fail)/date-sha1

* Testing -> use   CRD_SETUP_ISTIO_PREINSTALL_DIR="${ARGS[0]}"

gsutil cp /Users/joseret/go112/src/github.com/GoogleCloudPlatform/anthos-appconfig/scripts/crd-setup-helper.sh  \
 gs://anthos-appconfig_public/install/scripts/crd-setup-helper.sh

gcloud builds submit --config=tests/setup/cloudbuild.yaml  \
   tests/setup/jobtemp  --project anthos-appconfig --async --machine-type=n1-highcpu-8  \
   --substitutions="${PARM_SUBS}"