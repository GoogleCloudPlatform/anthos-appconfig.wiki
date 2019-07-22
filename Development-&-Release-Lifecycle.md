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

```bash
PARM_SUBS=''
PARM_SUBS="${PARM_SUBS}_BRANCH_NAME=master"
#PARM_SUBS="${PARM_SUBS},_STEPS_X=CLUSTER1"
PARM_SUBS="${PARM_SUBS},_REF_PATH=SHA_MANUAL_RELEASE"
PARM_SUBS="${PARM_SUBS},_POTENTIAL_VERSION=v0.3.1"
#PARM_SUBS="${PARM_SUBS},_INPUT_SHA_LONG=$(git rev-parse --verify HEAD)"
PARM_SUBS="${PARM_SUBS},_INPUT_SHA_LONG=e9e56c53e5487d38d6d1fb7857f3cc7ce4b5f49a"
gcloud builds submit --config=tests/setup/cloudbuild.yaml  \
   tests/setup/jobtemp  --project anthos-appconfig   \
   --substitutions="${PARM_SUBS}"
   

## Cut the latest successful one


## Build Information

https://pantheon.corp.google.com/storage/browser/anthos-appconfig_build_reports/build_test

* Folders
  - Build/(success or fail)/date-sha1
  
