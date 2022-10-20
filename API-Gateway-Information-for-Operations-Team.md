## Brief Description
HNS-ESB provides mechanism for accessing the Ministry of Health's HL7v2 messaging services. The application is abstracted by Kong API gateway for additional layer of security and access management. This page contains information on API gateway configuration for HNSESB application. It is created mainly for operations team to manage API Gateway configurations of this project.

<Diagram of API gateway with HNSESB>

## Routes
We have 2 routes defined for HNSESB API:
* **Version**: A get route to determine HNSESB application version
* **HL7V2**: A post route to submit HL7V2 messages. Use this link to get more information.


## Access information:
Depending upon your role in HNSESB operations team, user may have access to following items:
1.Namesapce in HNSESB API Gateway: For web access of HNSESB API. With web access, users can
* View or update the API configuration like plugin update, add or remove API, rate limiting.
* View API usage metrics.
* Approve or reject consumer requests.
* Grant / revoke access of other users.
* View or update the service accounts.
2.SVN Access: Access for https://subversion.hlth.gov.bc.ca/svn/HNSecure/branches/HNIModernization/api-gateway-config to view or update API gateway configuration via CLI. For information on how to use GWA CLI, check out this link: https://api.gov.bc.ca/docs/platform-api-provider-user-journey.

## HNSESB API Gateway components:
**Namespace**: For publishing any API on API Gatweway, all teams require to create a namespace. HNSESB API's are registered under 'hnsesb-gold' namespace.
**Namespace access**: Namespace access can be granted or revoked via API gateway web interface. Admin with privilege of namespace access can grant/revoke access to other users.
**Service account**: API Gateway uses GWA CLI for configuration via command line. All CLI operations can only be performed by service account. Admin with '' privilege can manage service account of their namespace
**Authorization profile**: This section contains information of authorization profile for client management. HNSESB API is using key cloak for client management. So authorization profile must contain an account with privilege to create / update clients in respective keycloak. Admins can log in HNSESB namespace to find more information on current authorization account.

