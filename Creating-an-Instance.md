WIP

Steps for creating a new instance of this web application in Azure:

1. Create Web App in Azure
    - [Basics](https://user-images.githubusercontent.com/278006/147792190-f94a5c46-df7b-426e-9506-dd1dfb7fe337.png) (Runtime stack: .NET Core 3.1)
    - [Deployment](https://user-images.githubusercontent.com/278006/147792484-6a3cc37f-b218-487a-8100-ba8a20ba2d0a.png)
    - [Monitoring](https://user-images.githubusercontent.com/278006/147792673-086acd1c-6ec6-4a44-af53-95169704d259.png) (Application Insights not required)
    - [Tags](https://user-images.githubusercontent.com/278006/147795528-f3bed0bd-12ef-4308-b3ec-b1c7d4b3eeb8.png) (Tags not necessary)
    - [Review + create](https://user-images.githubusercontent.com/278006/147795630-5ea7b5fa-048a-489b-ad54-9f1e2e5ad7e5.png)
    - [Deployment in progress...](https://user-images.githubusercontent.com/278006/147795805-604117d4-7817-41c4-ab40-9c712720bbe9.png)
    - [Deployment Complete](https://user-images.githubusercontent.com/278006/147795985-ee003dc0-eea7-4df2-8a1f-029aeb54cf59.png)
1. Update Deployment Configuration in GitHub
    - Navigate to the "workflows" folder and open [the new YAML file that Azure just created](https://user-images.githubusercontent.com/278006/147796491-1075980a-c2dd-4d95-bfe5-a1b827ac7fc3.png) (filename starting with "master_")
    - Copy [the app-name and publish-profile values](https://user-images.githubusercontent.com/278006/147796564-d533a806-2596-41db-89c6-02d4d61f71a1.png) from the new YAML file
    - Navigate again to the "workflows" folder and open [deploy_to_azure.yml](https://user-images.githubusercontent.com/278006/147796491-1075980a-c2dd-4d95-bfe5-a1b827ac7fc3.png) (filename starting with "master_")
    - In deploy_to_azure.yml, and using the copied app-name and publish-profile values taken from the Azure-created YAML file, create [a new "Deploy to" step like the others](https://user-images.githubusercontent.com/278006/147796612-70c7a183-ecec-4568-9afd-c28ead0e0213.png), careful to set the "if" condition correctly.

WIP