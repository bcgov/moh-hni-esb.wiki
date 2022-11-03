## Brief Description
HNS-ESB provides mechanism for accessing the Ministry of Health's HL7v2 messaging services. The application is abstracted by Kong API gateway for additional layer of security and access management. This page contains detail information on API gateway configuration for HNSESB application. 

![](https://github.com/bcgov/moh-hni-esb/blob/main/wiki/images/hnsesb-apigateway.drawio.png)

## Access information:

**1. HNSESB API Provider access**: HNSESB operation team member will require IDIR to get access to HNSESB namespaces in test (https://api-gov-bc-ca.test.api.gov.bc.ca/) and production environment(https://api.gov.bc.ca/). For requesting access, please reach out to the CGI SPOC (AMSSPOC.vic@CGI.com). 
After access is granted, user can login as API provider. Depending upon your role in HNSESB operations team, user can perform following operations:

     * View or update the API configuration like plugin update, add or remove API, rate limiting.

     * View API usage metrics.

     * Approve or reject consumer requests.

     * Grant / revoke access of other users.

     * View or update the service accounts.

Home page for API provider after login:
![](https://github.com/bcgov/moh-hni-esb/blob/main/wiki/images/Namsepace-homepage.PNG)

**2. SVN Access**: Access for https://subversion.hlth.gov.bc.ca/svn/HNSecure/branches/HNIModernization/api-gateway-config to view or update API gateway configuration via CLI. For information on how to use GWA CLI, check out this link: https://api.gov.bc.ca/docs/platform-api-provider-user-journey.


## Routes
We have 2 routes defined for HNSESB API:
* **Version**: A get route to determine HNSESB application version. Route URL from test instance: https://hnsesb-dev-api-gov-bc-ca.test.api.gov.bc.ca/version
* **HL7V2**: A post route to submit HL7V2 messages. Route URL from test instance: https://hnsesb-dev-api-gov-bc-ca.test.api.gov.bc.ca/hl7v2.



## HNSESB API Gateway components:
**Namespace**: For publishing any API on API Gatweway, all teams require to create a namespace. HNSESB API's are registered under 'hnsesb-gold' namespace.

**Namespace access**: Namespace access can be granted or revoked via API gateway web interface. Admin with privilege of namespace access can grant/revoke access to other users.

**Gateway Services**: List of services from the API Owner perspective. It also provides link for Kibana dashboard for full metrics.

**Products**: Each environment is classified as a different product. HNSESB API has 4 products: dev, test, sandbox and production across 2 environments.

**Consumers**: API provider can check the list of approved or pending API consumers via Consumer section. 

**Service account**: API Gateway uses GWA CLI for configuration via command line. All CLI operations can only be performed by service account. Admin with 'CredentialIssuer.Admin' privilege can manage service account of their namespace

**Authorization profile**: This section contains information of authorization profile for client management. HNSESB API is using key cloak for client management. So authorization profile must contain an account with privilege to create / update clients in respective keycloak. Admins can log in HNSESB namespace to find more information on current authorization account.

## Kong Plugins used for HNSESB API
HNSESB API is using JWT plugin of Kong API. Consumers need to use their client id and secret to generate a JWT token. Each of the HNSESB API rest call require that JWT token as part of header. Following is plugin config snippet from API gateway file in SVN:

`  plugins:`

  `- name: jwt-keycloak`

    `tags: [ ns.hns-esb-dev ]`

    `enabled: true`

    `config:`

      `client_roles: null`

      `allowed_iss:`

      `- https://common-logon-dev.hlth.gov.bc.ca/auth/realms/v2_pos`

      `run_on_preflight: true`

      `iss_key_grace_period: 10`

      `maximum_expiration: 0`

      `claims_to_verify:`

      `- exp`

      `cookie_names: []`

      `scope: [system/*.write]`

      `uri_param_names:`

      `- jwt`

      `roles: null`

      `well_known_template: https://common-logon-dev.hlth.gov.bc.ca/auth/realms/v2_pos/.well-known/openid-configuration`

      `anonymous: null`

      `algorithm: RS256`

      `realm_roles: null`

      `# Config recommended by API Gateway team. `
      `# This will use the azp claim in the token to map to a Consumer ID in Kong.. which will then allow you to (1) see metrics about individual Consumer activity (what routes they call, # of calls, etc) over time, and (2) you can apply controls like IP restrictions or rate limiting`
      `# Revision: With customer_match as true, Vendors can not use old client ids. API gateway throws error: "No consumer found for token"`

      `consumer_match: true`

      `consumer_match_claim_custom_id: false`

      `consumer_match_ignore_not_found: true`

      `consumer_match_claim: azp`

For full configuration of all routes of HNSESB API, please refer to configuration files stored in SVN.

## Additional links
**HNSESB API Production and Sandbox environments** https://api.gov.bc.ca/ and https://api.gov.bc.ca/devportal/api-directory/3111?preview=false

**HNSESB API Test and Dev environments** https://api-gov-bc-ca.test.api.gov.bc.ca/. This environment does not have APIs published in API directory. Developers with namespace access can preview the API after login.

**APS (API Gateway Platform Service team) Documentation** https://api.gov.bc.ca/docs

**How to invoke HNSESB API** https://github.com/bcgov/moh-hni-esb/wiki/Getting-Started

**Kong API** https://konghq.com/

**Kong JWT** https://docs.konghq.com/hub/kong-inc/jwt/

**SVN Location** https://subversion.hlth.gov.bc.ca/svn/HNSecure/branches/HNIModernization/api-gateway-config


