1. Project overview
    * The DogLog is an organizational app to keep track of various aspects of a pet's needs (e.g. vet appointments, flea treatments, exercise, meals, and inventory).
    * The DogLog reminds the user if flea treatments are missed, vet appointments are coming up, treat inventory is low, etc.
2. SDKs and tools
    * Install **.NET SDK version 8** from the [official page](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) or through packages in your local distro.
    * Install **git** from the [official page](https://git-scm.com/downloads) or through packages in your local distro.
3. Clone the Repository in your local machine
    * Run the following code in your terminal:
        *  `git clone https://github.com/optometristan/CS690-FinalProject-DogLog.git`
4. Testing
    * Change directory into the solution folder
        * `cd DogLogProject`
    * Run the test command
        * `dotnet test` If you can see the tests passing, you successfully have the development environment.
5. Running
    * Go inside the project directory
    * Change directory into the solution folder
        * `cd DogLogProject`
    * Change directory into the project folder
        * `cd DogLog`
    * Run the project
        * `dotnet run`
6. Development
    * **Note:** The repository is protected so you can not directly commit to the main branch. Please follow the steps to contribute to the project:
        * Create a branch
        * Make your changes
        * Test locally and make sure they pass
        * Commit/push your branch
        * Create a pull request
7. Making a release
    * Inside the solution directory:
        * Publish your directory
            * `dotnet publish`
        * Create a zip file of executables
            * `zip -r DogLogProject.zip *`
        * Create a new release in GitHub with the appropriate version number and notes 

