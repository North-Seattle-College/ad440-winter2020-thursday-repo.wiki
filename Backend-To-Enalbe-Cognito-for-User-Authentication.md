# Overview
This is for sprint3 Cognito user pool implementation only. For detail tech discussions and identity pool related topics, see [here](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/wiki/AWS-Cognito).

# Implementation
A new user pool is created using the AWS official documentation and [this guide](https://weekly.elfitz.com/2019/01/28/how-to-protect-an-api-via-cognito-federated-identities-and-test-it-in-paw-postman/).

The setup follows the guide and chosen the no client app secret route, and use email as the sole username to log in.

## OAuth2.0 setting
Both **Authorization code grant** and **Implicit grant** are chosen as OAuth flows. 
OAuth scope is email and openid.

## Domain and URLs
We use auth.{rootdomain} as the **domain name**, and auth.{rootdomain}/logout and auth.{rootdomain}/callback for **logout** and **callback** respectively.

This generates a url for hosted login page in the following format:

`{domain name}/login?client_id={client id}&response_type=token&redirect_uri={callback}`

## Client Id
The client id for the project is can be found under **Cognito/ User Pools console/App integration/App client settings/ID**.

# To Test
For testing purpose, go to **Cognito/ User Pools console/App integration/App client settings** find client ID and change the **Callback URL(s)
