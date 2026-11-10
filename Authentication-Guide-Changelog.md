# Receipt of Waste API Authentication Guide  Changelog 
Use this Changelog to learn about all Authentication Guide documentation changes.


##  November 9th 2026
### Features

Updated curl scripts for testing credentials:

From:

curl --request POST \
  --url "https://waste-movement-external-api-75ee2.auth.eu-west-2.amazoncognito.com/oauth2/token" \
  --user "$CLIENTID:$CLIENTSECRET" \
  --header "Content-Type: application/x-www-form-urlencoded" \
  --data "grant_type=client_credentials"

To:

curl --request POST --url https://waste-movement-external-api-75ee2.auth.eu-west-2.amazoncognito.com/oauth2/token --user "$CLIENTID:$CLIENTSECRET" --header "Content-Type: application/x-www-form-urlencoded" --data "grant_type=client_credentials"

