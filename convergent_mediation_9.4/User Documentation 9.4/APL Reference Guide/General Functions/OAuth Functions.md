This section describes functions that relates to OAuth operations.

The following functions for OAuth described here are:

1

validateJwt
===========

Validates an incoming OAuth JWT.

claimsToValidate, //Optional string algorithm //Optional)\]\]>

Parameters
----------

**Parameter**

**Description**

`openIdServer`

This is the URL for the JWKS server. It stores the JWKS in the cache.

**Example - JWKS Cache**

The cache is accessible only from the backend and cannot be updated by users. It is used to reduce the number of connections to the `openIdServer` and will be reset if the workflow is aborted.

`token`

This refers to the JWT (Json Web Token) that needs to be validated.

`claimsToValidate`

An optional map field to declare the claims as well as the corresponding value to validate against the token.

`algorithm`

An optional field to verify the signing algorithm used by the token. The possible values could be RSA256, RSA384, RSA512, ECDSA256, ECDSA384, ECDSA512. By default, the APL function uses RSA256.

Returns

An error message on validation failure. Null on validation success.

**Example - validateJwt**

Example of the validateJwt function with optional values for claims and algorithm populated.

claimsToValidate = mapCreate(string, any); mapSet(claimsToValidate, "appidacr", "2"); mapSet(claimsToValidate, "aud", "ae47e8fd-b2be-4626-a7b5-19d28961ba1e"); string error\_message = JwtValidation.validateJwt("https://10.60.10.30/endpoint", token, claimsToValidate, "RSA512");\]\]>

validateAndDecodeJwt
====================

Validates an incoming OAuth JWT with the error message and decoded payloads as return.

claimsToValidate, //Optional string algorithm //Optional)\]\]>

Parameters
----------

**Parameter**

**Description**

`openIdServer`

This is the URL for the JWKS server. It stores the JWKS in the cache.

**Example - JWKS Cache**

The cache is accessible only from the backend and cannot be updated by users. It is used to reduce the number of connections to the `openIdServer` and will be reset if the workflow is aborted.

`token`

This refers to the JWT (Json Web Token) that needs to be validated.

`claimsToValidate`

An optional map field to declare the claims as well as the corresponding value to validate against the token.

`algorithm`

An optional field to verify the signing algorithm used by the token. The possible values could be RSA256, RSA384, RSA512, ECDSA256, ECDSA384, ECDSA512. By default, the APL function uses RSA256.

Returns

An JwtValidationResult UDR which consists of error message on validation failure and decoded payloads. The error message will be Null on validation success.

**Example - validateAndDecodeJwt**

Example of the validateAndDecodeJwt function with optional values for claims and algorithm populated.

claimsToValidate = mapCreate(string, any); mapSet(claimsToValidate, "appidacr", "2"); mapSet(claimsToValidate, "aud", "ae47e8fd-b2be-4626-a7b5-19d28961ba1e"); JwtValidationResult result = (JwtValidationResult) JwtValidation.validateAndDecodeJwt("https://10.60.10.30/endpoint", token, claimsToValidate, "RSA512"); // To get the decoded payloads map claimsMap = result.claims; debug(mapGet(claimsMap, "client\_id")); // To get the error message debug(result.errorMessage); \]\]>

  
This chapter includes the following section:

*   JWT Validation Result UDR