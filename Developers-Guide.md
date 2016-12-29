# Setting up the developer environment

1. Install Java JDK 8
2. Install gradle
3. Install git
4. Install Eclipse (or any other IDE)
5. Clone this git repository
6. Build the project: > gradle stage
7. Create the Eclipse project files: > gradle eclipse
8. Import project into Eclipse: File > Import > General > Existing Projects into Workspace
9. Run it 
    - from command line:
    >set PORT=5000
    >java -jar build/lib/apt-erp-1.0-all.jar apt.erp.Main
    - From eclipse: set the PORT environment variable in the run configuration and run apt.erp.Main



