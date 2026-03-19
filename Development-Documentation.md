The purpose of this document is to replicate the development environment for this software project.

# SDK & Tools
* Install .NET SDK Version 10 from the official page [.NET SDK](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks) or through packages in Linux distro
* Install Git from the official page [GIT](https://git-scm.com/) or through packages in Linux distro

# Clone the repository into your local
* Execute the following command to clone it into your local
  * `git clone https://github.com/amciaver/CS690-FinalProject-TripTracker`

# Testing
*  CD into the solution folder
   * `cd TripTrackerProject`
* Ensure the application features perform as expected, unit tests will be implemented in future iterations


# Running the software
* Go inside the project directory and run
  * `cd TripTrackerProject` CD into solution folder
  * `cd TripTrackerProject` CD into project folder
  * `dotnet run`

# Development
Please follow the steps to contribute to the project:

1. Create a branch
1. Make changes
1. Test locally
1. Commit/push your branch
1. Create a pull request

# Making a release
* Inside the solution directory
  * `dotnet publish`
  * Copy/paste `trips.txt` file to the publish folder noted in the output of the command
  * `zip -r TripTrackerProject.zip * `to create the zip file of the executables
* Create a new release in GitHub with the appropriate version number and any notes
