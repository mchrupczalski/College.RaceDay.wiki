# Set up and Build
To obtain the latest release open the [releases page](https://github.com/mchrupczalski/College.RaceDay/releases) 
and download the latest version.  
The release is a zip file containing the compiled executable and the required libraries.  
In addition, the release page contains the source code for the release.  

![Release Page](./img/github_release_page.png)

## (optional) Compile from Source
To compile the project from source, you will need to have the following installed:
- [Visual Studio 2019](https://visualstudio.microsoft.com/downloads/)  
or  
- [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/)  
or  
- [Visual Studio Code](https://code.visualstudio.com/download) with the [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) extension.  

Alternatively, you can use the [dotnet CLI](https://dotnet.microsoft.com/download/dotnet/6.0) to compile the project.

### dotnet CLI
To compile the project using the dotnet CLI, you need to download the source code from the release page. (link available above)  
Once downloaded, navigate to the download directory and unzip the file.  
Next:
1. Open a terminal window in the unzipped directory.
2. Run the command `dotnet build` to build the solution.
3. Run the command `dotnet run --project ./src/RaceDay.WpfUi/RaceDay.WpfUi.csproj` to run the project.