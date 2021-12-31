Follow the steps below to create a new Azure instance of this web application.

## Create a new Web App (App Service)
This step creates the new, empty Web App in Azure.
* Navigate to [the Azure Portal](https://portal.azure.com)
    * "Create a resource" of type: Web App
        * [Basics](https://user-images.githubusercontent.com/278006/147792190-f94a5c46-df7b-426e-9506-dd1dfb7fe337.png) (Runtime stack: .NET Core 3.1)
        * [Deployment](https://user-images.githubusercontent.com/278006/147792484-6a3cc37f-b218-487a-8100-ba8a20ba2d0a.png)
        * [Monitoring](https://user-images.githubusercontent.com/278006/147792673-086acd1c-6ec6-4a44-af53-95169704d259.png) (Application Insights not required)
        * [Tags](https://user-images.githubusercontent.com/278006/147795528-f3bed0bd-12ef-4308-b3ec-b1c7d4b3eeb8.png) (Tags not necessary)
        * [Review + create](https://user-images.githubusercontent.com/278006/147795630-5ea7b5fa-048a-489b-ad54-9f1e2e5ad7e5.png)
        * [Deployment in progress...](https://user-images.githubusercontent.com/278006/147795805-604117d4-7817-41c4-ab40-9c712720bbe9.png)
        * [Deployment Complete](https://user-images.githubusercontent.com/278006/147795985-ee003dc0-eea7-4df2-8a1f-029aeb54cf59.png)

With the new, empty App Service created, it does not yet contain this repository's software. The next step updates this repository's deployment configuration so that GitHub knows how to deploy this repository's web application to this new Azure instance.

## Update the Deployment Configuration in GitHub
This step prepares GitHub to deploy the web application to Azure.
* Navigate to the "workflows" folder and open [the new YAML file that Azure just created](https://user-images.githubusercontent.com/278006/147796491-1075980a-c2dd-4d95-bfe5-a1b827ac7fc3.png). (filename starting with `master_`)
* Copy the `app-name` and `publish-profile` values from the new YAML file (in [this example screenshot](https://user-images.githubusercontent.com/278006/147796564-d533a806-2596-41db-89c6-02d4d61f71a1.png), they're obscured and located on lines 54 and 56).
* Navigate again to the "workflows" folder and open [deploy_to_azure.yml](https://user-images.githubusercontent.com/278006/147796491-1075980a-c2dd-4d95-bfe5-a1b827ac7fc3.png).
* In deploy_to_azure.yml, create a new "Deploy to" step like the others, careful to set the `if` condition correctly.
    * In [this example screenshot](https://user-images.githubusercontent.com/278006/147796612-70c7a183-ecec-4568-9afd-c28ead0e0213.png), line 106 represents what's being created, duplicating what's already on line 97.
        * Use the `app-name` and `publish-profile` values taken from the Azure-created YAML file (the one whose filename starts with `master_`).

With its Deployment Configuration updated, GitHub is ready to deploy the web application to Azure, but Azure doesn't yet know about the web application's runtime configuration (for this new instance). The next step creates in the instance the configuration/environment variables which the web application needs at runtime, which is necessary before deploying the web application to Azure.

## Update the Runtime Configuration in Azure
This step gives Azure the necessary runtime configuration information.
* Browse again to our new "App Service" in [the Azure Portal](https://portal.azure.com).
* [Under Settings, choose "Configuration"](https://user-images.githubusercontent.com/278006/147837463-d9addc33-082a-47f4-abb0-f878502a0bf7.png), and then ["Advanced Edit"](https://user-images.githubusercontent.com/278006/147837414-b93bedeb-ec75-4713-955b-8102e5028eba.png).
* Specify [the Configuration values](https://user-images.githubusercontent.com/278006/147837532-7e1df5bf-bfe7-4456-9681-715108c6f8f3.png) appropriately.
    * See [Environment Variables](https://github.com/evmadden/SDCexp1/wiki/Running-the-Web-Application#environment-variables) for reference.

With its Runtime Configuration updated, Azure is ready to run the web application. The next step deploys the web application to Azure.

## Deploy to Azure
This step deploys the web application to Azure.
*  Navigate to ["Deploy to Azure" in the "Actions" section of this repository](https://github.com/evmadden/SDCexp1/actions/workflows/deploy_to_azure.yml).
* Click the "Run workflow" dropdown.
* Specify [the proper inputs](https://user-images.githubusercontent.com/278006/147837826-4e9fb9b3-207a-47b1-94f4-b1462544c17f.png).
* Click the "Run workflow" button.
* Wait for the deployment jobs to [complete successfully](https://user-images.githubusercontent.com/278006/147837975-35d04033-9c54-4b86-9a61-ea9c940f419e.png).

Deployed to Azure, the web application is now ready for use, but it doesn't yet know about participants, and so participants cannot yet login. The next step demonstrates that participants cannot yet login and use the system.

## Observe Missing Participant IDs
This step demonstrates that participants cannot yet login.
* Navigate to the new Azure instance's homepage URL.
* Try to login with any Participant ID (42, for example).
* Observe that [the Participant ID is not found](https://user-images.githubusercontent.com/278006/147838033-afa30936-47e7-4b34-9229-415bb7303b22.png).
    * This is because this new Web App instance has not yet been configured with participants.

The next step gives the system its participant information, which will allow participants to login and use the system.

## Configure Participants
This step gives the system participant information.
* Browse to the "App Service" properties in [the Azure Portal](https://portal.azure.com).
* Under "Development Tools", choose ["Advanced Tools"](https://user-images.githubusercontent.com/278006/147838185-8bcd2a4b-b845-4327-ba1e-e9663f956d47.png).
* From the "Advanced Tools" top navigation menu, choose ["Debug console > CMD"](https://user-images.githubusercontent.com/278006/147838227-1d23f82c-9ec7-4331-9df2-4e67a8deedaf.png).
* Browse to the site/wwwroot/_csv folder and observe that [it is empty](https://user-images.githubusercontent.com/278006/147838268-b9c0c86f-c091-48e8-934e-8bc2236be914.png).
    * This is where Participant IDs must be defined, in a file named `ParticipantRecords.csv`.
* Create [a new file named ParticipantRecords.csv](https://user-images.githubusercontent.com/278006/147838329-2f9393e3-6000-4a41-b1cc-9d151ae8f976.png).
* Edit the file to define [participants as ID,Active](https://user-images.githubusercontent.com/278006/147838345-456c8250-3b4c-449e-b2ee-ee4edf547bbd.png).

## Ready for Use

With the above steps completed, the web application is running, participants are able to login, and the new Azure instance is now ready for use. Yay! 🎉