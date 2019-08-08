# Anthos Application Configuration

This project is intended to simplify the management of microservices on top of the Google Anthos platform. This is implemented using a single Kubernetes CRD (Custom Resource Definition) that provides high-level configuration options. The associated controller translates these high level policies into low-level kubernetes/istio resources, actively watching and correcting for configuration drift.

## Target Audience

This CRD was built with a multi-team organizational structure in mind:

* The developer team 
* The platform team

The platform team would have the permissions necessary to make changes to the app config CRD (typically applied via Anthos Config Management). This allows for centralized management of policies related to service authentication and authorization, secret injection, egress policies, required labels, etc. This allows the platform team to improve the security of the entire system by promoting a system focused on least-privilege interactions.

This allows the developer team to separately deploy their applications (i.e. Kubernetes Deployments) that operate within the guardrails dictated by the Platform team.

## High Level Diagram

[[/images/global/ApplicationConfigTemplate.png|ApplicatinConfigTemplate High Level View]]
