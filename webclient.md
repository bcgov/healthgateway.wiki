# WebClient

## WebClient Configuration

You will need your IDIR to download the Client Registries Auth [zip package](https://hlth.sp.gov.bc.ca/sites/EHLTH/ihit/HSIMIT/Gateway%20Shared%20Folder/00.%20Health%20Gateway%20Agile/zz.%20Protected/HGWAY_HI1.zip).  

Unzip to a secure location on your local machine.

Create a local appsettings file:

```bash
cd $GATEWAYHOME/Apps/Medication/src/
code appsettings.local.json
```

Add the following text:

```bash
{
    "ContentSecurityPolicy": {
      "connect-src": "https://spt.apps.gov.bc.ca/com.snowplowanalytics.snowplow/tp2 https://dev.oidc.gov.bc.ca/ http://localhost:*/  http://[YOUR IP]]:*/ ws://[YOUR IP]]:*/",
      "frame-src": "https://dev.oidc.gov.bc.ca/"
    },
    "PatientService": {
      "ClientRegistry":{
        "ClientCertificate": {
          "Path": "[YOUR PATH]/HGWAY_HI1.pfx",
          "Password": "[Ask team for password]"
        }
      }
    }
}
```

Add the following text, changing [YOUR IP] to your actual IP.

```bash
{

}
```

Save the file.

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
