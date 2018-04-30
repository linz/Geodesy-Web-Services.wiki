
## Retrieving all API endpoint definition 
refer to https://spring.io/guides/gs/rest-hateoas/, if you need some help in reading the docs

`curl -s  https://sitelogdev-webservices.geodesy.linz.io/profile/ |jq -r '._links| to_entries[] | "\(.key), \(.value | .href)"'`

## Retrieving/Listing the data records from Webservices endpoints

Note: The public can always execute READ from API, so you don't need authorisation or authenticating yourself before using those services.


## Updating/Maintaining the data in WebServices endpoints

Note: Sitelog Manager of different Environments(Dev,Test,Prod) are using different User pool, thus in order to gain authorised access, you need to authenticated with respective Cognito user endpoints.

Either in your browser or from command lines, you need to authenticate yourself first, and you need use your session token that is returned to perform privileged actions.

