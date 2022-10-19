# Brief Description
HNS-ESB provides mechanism for accessing the Ministry of Health's HL7v2 messaging services. The application is abstracted by Kong API gateway for additional layer of security and access management. This page contains information on API gateway configuration for HNSESB application. It is created mainly for operations team to manage API Gateway configurations of this project.

<Diagram of API gateway with HNSESB>

## Routes
We have 2 routes defined for HNSESB API:
* Version: A get route to determine HNSESB application version
* HL7V2: A post route to submit HL7V2 messages. Use this link to get more information.

## Access information:
Depending upon your role in HNSESB operations team, user may have access to following items:
1.  Namesapce in HNSESB API Gateway: For web access of HNSESB API. With web access, users can
* > View or update the API configuration like plugin update, add or remove API, rate limit.
* > View API usage metrics
* > Approve or reject consumer requests
* > Grant / revoke access of other users
* > View or update the service accounts
* > View or update
* SVN link for : To view or update API gateway configuration via CLI. For infomration on how to use GWA CLI, check out this link
