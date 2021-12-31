Follow these instructions to run the web application locally (and there's [a section at the bottom about running it in Azure](https://github.com/evmadden/SDCexp1/wiki/Running-the-Web-Application#creating-an-azure-instance)).

- clone the repository to your local workstation
- install [.NET Core 3.1 SDK](https://dotnet.microsoft.com/download/dotnet-core/3.1)
- review the rest of this page for other instructions/information
- `dotnet run` from within [src/SDCode.Web](/evmadden/SDCexp1/tree/master/src/SDCode.Web)
  - browse to the local URL provided

## Environment Variables

A few environment variables must be created and maintained.

| Variable  | Relevance |
| ------------- | ------------- |
| ASPNETCORE_ENVIRONMENT  | [defines which configuration is used at runtime](/evmadden/SDCexp1/search?q=ASPNETCORE_ENVIRONMENT)  |
| SENDGRID_API_KEY  | [used by the email notifications feature](/evmadden/SDCexp1/search?q=SENDGRID_API_KEY)  |
| PASSWORD_ADMIN  | [used when deleting records](/evmadden/SDCexp1/search?q=PASSWORD_ADMIN)  |
| PASSWORD_EXPORT  | [used when exporting records](/evmadden/SDCexp1/search?q=PASSWORD_EXPORT)  |

The repository provides no default value for SENDGRID_API_KEY, but it sets both PASSWORD variables to 'password' (override by defining the same variables in your environment, and of course when deploying).

## Logging In

The application's home screen invites study participants to "login":

![image](https://user-images.githubusercontent.com/278006/116007271-90726d00-a5d4-11eb-9d4e-bd94e783d068.png)

Only "Active" participants may login. Participant identifiers and their active status are manually managed out of the system, in a file not included in the repository. This file must be created and manually maintained, such that participants are manually sent their participation identifiers outside of the system (typically via email).

`src\SDCode.Web\_csv\ParticipantRecords.csv` must be manually created as a CSV file with two columns:

| Variable  | Value |
| ------------- | ------------- |
| ID  | typically a short number, but technically a string  |
| Active  | a boolean, expressed as either a 1 or a 0  |

Example:

| ID  | Active |
| ------------- | ------------- |
| 42  | 1  |

![image](https://user-images.githubusercontent.com/278006/116007615-3ffc0f00-a5d6-11eb-9763-e402c722c2c5.png)

## Deleting Records

To delete any record from the system, browse to `/Admin` and provide the password defined above.

## Exporting Records

To export all records from the system as CSV files, browse to `/Export` and provide the password defined above.

## Creating an Azure Instance
For help running the web application in Azure, see [Creating an Azure Instance](https://github.com/evmadden/SDCexp1/wiki/Creating-an-Azure-Instance).