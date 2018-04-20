OMeta provides support for users to load and query data using a command line interface (CLI) in addition to the graphical user interface (GUI).  It also enables users to configure a study and customize metadata for new studies from simple CSV files.  

Update following properties in your script files:

**URL=** or **SRVR=** Server path  
**JAVA=** Java path  
**CLI=** CLI folder path that has ometaApp.jar and lib/ folder  

> URL=http-remoting://localhost:8080  
> JAVA=.../java/1.8.0/bin/java  
> CLI=.../ometa/cli/

### bulk_loader.sh

Bulk Loader checks the new files uploaded through GUI and process them. We recommend you to setup a cronjob in order to check files regularly. 

> */2 * * * * .../ometa/cli/bulk_loader.sh >> .../ometa/log/bulk_loader.log 2>&1

### json_producer.sh

This script generates json files same as GUI (**Admin** > **Json Management** > **Generate JSON**)

### download_data.sh

You can download sample data triggering this script. Project Name and Event Name are required. Output directory is optional. If you don't specify output directory, file will be generated to the current directory. 

**USAGE:** .../ometa/cli/download_data.sh PROJECT_NAME EVENT_NAME OUTPUT_DIR

> .../ometa/cli/download_data.sh Test_Project SampleUpdate

### load_batch.sh

You can load data for single event. You can download template file by clicking on **Submit Data** page **Download Template** button which will be available after you choose Project Name and Event Name.

**USAGE:** .../ometa/cli/load_multiple.sh SETUP_FILE.csv OUTPUT_PATH

### load_multiple.sh

You can load multiple project/event metadata and lookup values. You just need to provide **CSV** file path. 

> Add an empty line between different setups.  

**USAGE:** .../ometa/cli/load_multiple.sh SETUP_FILE.csv

> .../ometa/cli/load_multiple.sh multiple_setup.csv

**Syntax:**

> LookupValues  
> AttributeName,AttributeDataType,AttributeType
> 
> Project  
> ProjectName,ParentProjectName,ProjectLevel,Public
> 
> ProjectMetaAttributes  
> ProjectName,Label,DataType,Required,AttributeName,Desc,Options,Order
> 
> SampleMetaAttributes  
> ProjectName,Label,DataType,Required,AttributeName,Desc,Options,Order
> 
> EventMetaAttributes  
> ProjectName,EventName,SampleRequired,Label,DataType,Required,AttributeName,Desc,Options,Order
