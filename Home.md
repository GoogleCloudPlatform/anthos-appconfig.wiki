# Anthos Application Configuration

This project is intended to simplify the management of microservices on top of the Google Anthos platform. This is implemented using a single Kubernetes CRD (Custom Resource Definition) that provides high-level configuration options. The associated controller translates these high level policies into low-level kubernetes/istio resources, actively watching and correcting for configuration drift.

## Target Audience

This CRD was built with a multi-team organizational structure in mind:

* The developer team 
* The platform team

The Platform team would have the permissions necessary to make changes to the app config CRD which would then enforce policies related to service authentication and authorization, secret injection, egress policies, required labels, etc. The app config improves the security of the entire system by easily allowing for privilege policies to be put into place.

This allows the developer team to separately deploy their applications (i.e. Kubernetes Deployments) that operate within the guardrails dictated by the Platform team.  

## High Level Diagram

[[/images/global/ApplicationConfigTemplate.png|ApplicatinConfigTemplate High Level View]]
