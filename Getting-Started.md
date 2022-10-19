# Overview
Welcome to the HNS-ESB API. This is a brief overview for developers on how to use this API.

## Basic Information about the API
The HNS-ESB API is different from the old system in that it does not use the HNSecure private network. It uses modern OAuth2 standards for secure, stateless and scalable authentication and authorization. Each transaction requires a valid OAuth2 JSON Web Token, or JWT.
## How to Get Started
### Prepare request message:
The HNS-ESB API will process an HL7v2 message (same as the old HNClient/HNSecure message type) that is base64 encoded and wrapped in an HL7 FHIR JSON message body. 
The base64 encoded V2 message should placed in the value of the “data” property in the JSON payload. 
An example of this message format can be found here:
[https://github.com/bcgov/bcmoh-iam-integration-guide/wiki/FHIR-message-specification-to-wrap-HL7v2-messages](https://github.com/bcgov/bcmoh-iam-integration-guide/wiki/FHIR-message-specification-to-wrap-HL7v2-messages)
(Note: this is not an actual full working HL7v2 message)
In this example the V2 message is:

`MSH|^~\&|A|A|A|SEND_FACILITY|20200214212005||ACK|1f2d5243-1a9a-4a83-9fb9-ce52315ff963|T|0.0`
`MSA|AA|20180101000000`

The base64 encoded V2 message is:

`TVNIfF5+XCZ8QXxBfEF8U0VORF9GQUNJTElUWXwyMDIwMDIxNDIxMjAwNXx8QUNLfDFmMmQ1MjQzLTFhOWEtNGE4My05ZmI5LWNlNTIzMTVmZjk2M3xUfDAuMA1NU0F8QUF8MjAxODAxMDEwMDAwMDA=`

The full JSON message body is:

         "resourceType": "DocumentReference",
   
         "status" : "current",
   
         "content": [{
   
                     "attachment": {
   
                        "contentType": "x-application/hl7-v2+er7",
   
                        "data": "TVNIfF5+XCZ8QXxBfEF8U0VORF9GQUNJTElUWXwyMDIwMDIxNDIxMjAwNXx8QUNLfDFmMmQ1MjQzLTFhOWEtNGE4My05ZmI5LWNlNTIzMTVmZjk2M3xUfDAuMA1NU0F8QUF8MjAxODAxMDEwMDAwMDA="
   
                     }

            }]
**Java Example**
The following example shows how you might do this in Java 11 but the general process can be following in any programming language. 
Base64 Encode the Hl7v2 message
In this case `v2Message` is the initial hl7v2 message

        public String convertToBase64String(String v2Message) {

		return new String(java.util.Base64.getEncoder().encode(v2Message.getBytes()));

	}

Add the Base64 encoded String to an JSON message body
	
               
          public static JSONObject createJsonObj(String hl7message) {

		net.minidev.json.JSONObject v2JsonObj = new JSONObject();

		// init a JSON object

		net.minidev.json.JSONArray contentArray = new JSONArray();

		net.minidev.json.JSONObject contentObj = new JSONObject();

		net.minidev.json.JSONObject attachmentObj = new JSONObject();

		attachmentObj.put(“contentType”, "x-application/hl7-v2+er7");

		attachmentObj.put(“data”, hl7message);

		contentObj.put(“attachment”, attachmentObj);

		contentArray.add(contentObj);

		v2JsonObj.put(“resourceType”, "DocumentReference");

		v2JsonObj.put(“status”, "current");

		v2JsonObj.put(“content”, contentArray);

		return v2JsonObj;

	}	

### API access registration:
To access the HNS-ESB API, you will need to request access on the BC Government API gateway. Steps for requesting access can be found here: 
https://github.com/bcgov/moh-hnclient-v2/wiki/HNS-Client-User-Journey#hns-esb-api-access-request-steps
The HNS-ESB Sandbox environment should be used for testing prior to moving to production.
If user is going to send messages to RTrans then an additional step is required from Registries team. User need to request registries team to add newly generated client id in RTrans configuration.If user is going to send messages to RTrans then an additional step is required from Registries team. User need to request registries team to add newly generated client id in RTrans configuration.
### API access approved:
Once access is requested and approved you will receive an email notification from the API Service Portal.  At this point you can use the Client ID and Secret provided during registration to retrieve an authentication token (see next section). 
### OAuth2.0 Authorization:
With your approved credentials (i.e. client-id and secret), you can generate an access token. This token should be part of the HTTP “Authorization” request header.

#### Curl Example:

`   curl -S -k -X POST \`

  `-H "Content-Type: application/x-www-form-urlencoded" \`

  `-d "grant_type=client_credentials" \`

  `-d "client_id=<your client id here>" \`

  `-d "client_secret=<your client secret here>" \`

  `https://common-logon-test.hlth.gov.bc.ca/auth/realms/moh_applications/protocol/openid-connect/token`

#### Postman Example
**Requesting access token:**
![Postman request 1](https://github.com/bcgov/moh-hni-esb/blob/main/openshift/pic1.png)
Update the fields in your REST client as

**Access Token URL**: Depending on approved request you need to use one of the following URL for requesting access token:

> Sandbox: https://common-logon-test.hlth.gov.bc.ca/auth/realms/moh_applications/protocol/openid-connect/token 

> Production: https://common-logon.gov.bc.ca/auth/realms/moh_applications/protocol/openid-connect/token 

**Client ID:** Your client id generated in API access registration step.

**Client Secret:** Your client secret generated in API access registration step.

**Scope:** system/*.write

After all the required fields are set, you can request new access token.

**Setting token in header:**

Make sure Authorization data to header is enabled and header prefix has a value as ‘Bearer’
![Postman request 1](https://github.com/bcgov/moh-hni-esb/blob/main/openshift/pic2.png)

### Send v2 message to HNS-ESB:
There are 2 instances available for HNS-ESB: Sandbox and Production. 
Sandbox: https://hnsesb.sandbox.api.gov.bc.ca/hl7v2 
Production: https://hnsesb.api.gov.bc.ca/hl7v2
You can send the request with the access token in the header and JSON wrapped encoded message in body to the approved endpoint.

### Process response:
Similar to the request message, the response message is Base64 encoded and placed in a JSON wrapper. The receiving client must unwrap the message and decode to determine the response from the downstream application. You can use any programming language or application framework to perform those tasks. Following code snippets are examples for doing the same using Java11:

Java Example for unwrapping and decoding the HL7v2 Message
Line of codes to unwrap and decode:

`FHIRJsonMessage encodedExtractedMessage = FHIRJsonUtil.parseJson2FHIRMsg(fhirMessageJSON);`

`String extractedMessage = StringUtil.decodeBase64(encodedExtractedMessage.getV2MessageData());`

Supporting methods:

`import net.minidev.json.JSONArray;`

`import net.minidev.json.JSONObject;`

`public static FHIRJsonMessage parseJson2FHIRMsg(final JSONObject jsonObj) {`

	`FHIRJsonMessage fhirJsonMsg = new FHIRJsonMessage();`

	`for (Entry<String, Object> hs : jsonObj.entrySet()) {`

		`String key = hs.getKey();`
		`Object value = hs.getValue();`
		`if (value instanceof String) {`

			`boolean parseJsonString = parseJsonString(fhirJsonMsg, hs);							
                                 `if (!parseJsonString) {`
					`return fhirJsonMsg;`
                		`} else if (key.equals(“content”) && value instanceof JSONArray) {`
			                 `boolean parseJsonArray = parseJsonArray(fhirJsonMsg, value);						
                                         `if (!parseJsonArray) {`
                  				`return fhirJsonMsg;`
		                  	`}`
                 		`} else`
		                 	`return fhirJsonMsg;`
                             	`}`
                        		`return fhirJsonMsg;`
                             	`}
`/**`
 `* @param fhirJsonMsg`
 `* @param value`
 `*/`

`private static boolean parseJsonArray(FHIRJsonMessage fhirJsonMsg, Object value) {`

	`JSONObject contentJson = (JSONObject) ((JSONArray) value).get(0);`

	`JSONObject attachmentJson = (JSONObject) contentJson.get(“attachment”);`

	`for (Entry<String, Object> attach : attachmentJson.entrySet()) {`

		`String attachKey = attach.getKey();`

		`Object attachValue = attach.getValue();`

		`if (attachKey.equals(“contentType”)) {`

			`fhirJsonMsg.setContentType(attachValue.toString());`

		`} else if (attachKey.equals(“data”)) {`

			`fhirJsonMsg.setV2MessageData(attachValue.toString());`

		`} else {`

			`logger.error("This is not an valid FHIR message!");`

			`return false;`

		`}`

	`}`

	`return true;`

`}`

`/**`

 `* @param fhirJsonMsg`

 `* @param key`

 `* @param value`

 `*/`

`private static boolean parseJsonString(FHIRJsonMessage fhirJsonMsg, Entry<String, Object> hs) {`

	`String key = hs.getKey();`

	`Object value = hs.getValue();`

	`boolean isParsed = true;`

	`if (key.equals(“resourceType”)) {`

		`fhirJsonMsg.setResourceType(value.toString());`

	`} else if (key.equals(“status”)) {`

		`fhirJsonMsg.setStatus(value.toString());`

	`} else {`

		`logger.error("This is not an valid FHIR message!");`

		`isParsed = false;`

	`}`

	`return isParsed;`

`}`


