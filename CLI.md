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

### load_batch.sh

### load_multiple.sh