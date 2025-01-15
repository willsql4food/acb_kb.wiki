# Getting Started with Google Big Query

## Setup Google Cloud Account

* Visit [Google Cloud](https://cloud.google.com) and walkthrough setting up an organization

* Consider changing name of default `My First Project`

* Configure OAuth - In `APIs & Services` visit `Credentials` choose to create an OAuth credential
    * It's okay that this is restricted to External unless you're a Workspace user
    * View the client information and download the secret JSON file
    * It may require a few hours for the credential to propagate and be ready for use
    * (I could not get this method working...)

* Alternately, configure a Service Account
    * In `APIs & Services` visit `Credentials` choose to create a Service Account
    * Follow the wizard and download the genereated file 
    * This connection method requires using a self-hosted integration runtime
        * Store the downloaded authorization JSON file on the SHIRT host in a location accessible to the service
        * Specify the file path in a linked service on your Data Factory

