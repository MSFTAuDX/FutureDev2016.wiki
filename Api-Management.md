To reproduce the Azure API Management demonstration as shown on stage, follow these steps:

* Provision a new API Management instance to manage your API (https://azure.microsoft.com/en-us/documentation/articles/api-management-get-started/#create-service-instance)

* Retrieve the web app's production URL created in step #1, and append /swagger/v1/swagger.json.  Verify that this URL returns the Swagger API specification in JSON.  Record this swagger API for use in the next step.

* Navigate to the API Management instance's "publisher portal" and import the API definition via the swagger URL noted in the previous step (https://azure.microsoft.com/en-us/documentation/articles/api-management-get-started/#create-api)

* Navigate to the developer API and call the newly imported API (https://azure.microsoft.com/en-us/documentation/articles/api-management-get-started/#call-operation)
