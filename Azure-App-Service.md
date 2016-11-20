To reproduce the demonstration as shown on stage, follow these steps to host the app in Azure App Service:
	a. Provision a new web app (see https://azure.microsoft.com/en-us/documentation/articles/app-service-web-get-started/ for more information)
	b. Set the following app settings (https://azure.microsoft.com/en-us/documentation/articles/web-sites-configure/#application-settings) for the new web app:
		ApplicationInsights:InstrumentationKey
		ConnectionStrings:TableStorage:ConnectionString	
		ConnectionStrings:TableStorage:NewsTableId	DxNews
		NotificationSettings:UrlCallback	
	c. Create a new deployment slot (https://azure.microsoft.com/en-us/documentation/articles/web-sites-staged-publishing/) called "staging", cloning the configuration setting for the production slot
	d. Connect the staging deployment slot to the github repository (https://azure.microsoft.com/en-us/documentation/articles/app-service-continuous-deployment/)
	e. After deployment, ensure the staging site is working correctly, by navigating to the URL specified in the "Overview" section of the staging web app in the portal
	f. Swap the staging and production slots to promote the code from staging into production (https://azure.microsoft.com/en-us/documentation/articles/web-sites-staged-publishing/#to-swap-deployment-slots)