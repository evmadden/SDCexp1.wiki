Follow these instructions to generate the base64 image data used by the web application.

- clone the repository to your local workstation
- install [.NET Core 3.1 SDK](https://dotnet.microsoft.com/download/dotnet-core/3.1)
- review the rest of this page for other instructions/information
- `dotnet run` from within [src/SDCode.Base64](/evmadden/SDCexp1/tree/master/src/SDCode.Base64)
- locate [src/assets/base64](/evmadden/SDCexp1/tree/master/src/assets/base64) on your workstation
- observe a zip file with recent timestamp
- extract this zip file
- in the extracted folder, observe many JSON files - this is the base64 data

## Specify Source Directory and Format

In your local [Program.cs](/src/SDCode.Base64/Program.cs), first set two variables:

| Variable  | Purpose |
| ------------- | ------------- |
| ImagesPath | the stimuli images folder from which to generate base64 data |
| FileExtension | the file extension of the stimuli images in `ImagesPath` |

Maybe discard these changes to the code after you're finished.