# WebClient

## Prerequisite

The Patient service needs to be [configured](./patient.md).

## WebClient Configuration

No special configuration required at this time.

## Run WebClient

### Command line

Open a new terminal/command Window to run the .Net application

```bash
cd $GATEWAYHOME/Apps/WebClient/src/
dotnet run
```

Open another terminal Window to run the VUE Cli

```bash
cd $GATEWAYHOME/Apps/WebClient/src/
npm run serve
```

### VS Code

* Select the WebClient project
* Say Yes or Accept any popups regarding adding assets for debugging
  * Select the Solution and click Enter which should create a .vscode/launch.json
* Click F5 or Run/Start Debugging

### Visual Studio

* Right Click on the solution and select Properties
* Select Multiple startup projects
* Set WebClient action to **Start**
* Click Ok
* Click F5 or Debug/Start Debugging

### Visual Studio for Mac

* Right Click on the solution and select set startup project
* Click on Create Run Configuration
* Ensure that the WebClient solution item is checked
* Click Ok
* Select Run Menu then Start Debugging

## WebClient Verification

* Open a Chrome session to [http://localhost:5000](http://localhost:5000)
* Authenticate with Virtual BC Services Card
* You will see a banner Error.  
* You should be able to Add/Edit/Delete Notes.
