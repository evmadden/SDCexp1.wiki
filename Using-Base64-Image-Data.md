Follow these instructions to use base64 image data in the web application.

- on your workstation, locate the [many JSON files](https://github.com/evmadden/SDCexp1/wiki/Generating-Base64-Image-Data) which are the base64 data
- add these JSON files to a *dedicated* folder within a PUBLIC repository hosted on GitHub
  - either add them to a local repository and then push, or upload them via GitHub.com directly
  - regarding "dedicated": this folder should contain no other base64 files (no other JSON files)
- within a given appSettings file of the web application, specify `ImageTypesUrlTemplate` per the format below

## ImageTypesUrlTemplate Format

`ImageTypesUrlTemplate` is used by the web application to serve image data to test participants. The URL points to [jsdelivr](https://en.wikipedia.org/wiki/JSDelivr), a popular [CDN](https://en.wikipedia.org/wiki/Content_delivery_network) which, for our web application, pulls base64 data from GitHub and serves it to our participants' browsers. The URL specification expects the following format:

`https://cdn.jsdelivr.net/gh/USERNAME/REPOSITORY@COMMIT/PATH/{0}.json`

| Variable  | Description |
| ------------- | ------------- |
| USERNAME | The name of the GitHub *user account* hosting the base64 data. |
| REPOSITORY | The name of USERNAME's GitHub *repository* hosting the base64 data. |
| COMMIT | The SHA of the specific *commit* whose data should be used. |
| PATH | Within the repository, the path to the *folder* hosting the JSON files |

A few examples of what `ImageTypesUrlTemplate` might look like:

- `https://cdn.jsdelivr.net/gh/johndoe/MyRepo@95381c94e655ff3894c0c41950fe726de6e120f7/SomeFolder/SomeSubFolder/whatever/{0}.json`
- `https://cdn.jsdelivr.net/gh/johndoe/MyRepo@95381c94e655ff3894c0c41950fe726de6e120f7/SomeFolder/{0}.json`
- `https://cdn.jsdelivr.net/gh/johndoe/MyRepo@f782270e1e4da72918b3c0860ef0a03ea7e625ad/SomeFolder/{0}.json`

### COMMIT
To know which COMMIT value to specify:
- in your web browser, go to the GitHub repository directory already hosting the base64 JSON files
- click the link/button that shows History for that folder (the link/button might mention "Commits")
- find the moment in time whose image data you want to use in the web application
- click the link/button that copies that commit's SHA to your clipboard (it might look like a clipboard)