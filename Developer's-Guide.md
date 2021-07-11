# Developer’s Guide
This guide includes locations on important pieces of code that must be modified to implement desired functionality.

## Passing AWS credentials
Since I do not plan to use a local docker configuration for this project in the long term (will likely migrate to [NAWS](https://onica.com/videos/what-is-cloud-native-development/) architecture), AWS credentials are hardcoded at the moment. 

To hardcode your AWS credentials (steps in installation guide for getting these):
* Navigate to the file ‘nhl_scrape.py’ within your code editor. 
* At the top of this file, the S3 client is initialized. Place your credentials in this block of code.
![editor1](https://user-images.githubusercontent.com/19720687/125184377-28065580-e1eb-11eb-931a-1a2952d8b8c7.png)

**_IMPORTANT_**: do not push code online that contains your credentials. If this happens by accident, immediately deactivate the associated access key to prevent unexpected resource usage inside your account.

## Setting backfill date
From the file ‘nhl_scrape.py’, the code block below initializes our dag:
![editor2](https://user-images.githubusercontent.com/19720687/125184378-28065580-e1eb-11eb-9d9e-68fab44ebe30.png)
* If you wish to backfill data, make sure the parameter ‘catchup’ is set to True
* To select a date you wish to start backfilling, modify the parameter ‘start_date’
* The parameter ‘schedule_interval’ is currently set to run the dag at 8:30am UTC every day. Change this if you’d like

## Deploying changes to webserver
When you make changes to the dag (change processing behavior, add additional events to store, etc.), modifications are built automatically after you save. 

To view your changes, refresh the webpage in your browser that is displaying the webserver.

## Running the DAG within the webserver
* When ready to test changes, ensure your containers are running and navigate to http://localhost:8080/. 
* Select ‘nhl_scrape’ from the dag menu
* Ensure the toggle on the upper left corner is in the ‘On’ position
* Manually run changes by clicking the play button on the right side of the screen and selecting ‘Trigger DAG’ from the drop down menu
![airflow_ui](https://user-images.githubusercontent.com/19720687/125184379-28065580-e1eb-11eb-8240-d246a2178108.png)
After successfully testing changes, you may additionally verify success by viewing updates to your S3 bucket within the AWS console (as pictured below).
![s3-console1](https://user-images.githubusercontent.com/19720687/125184380-28065580-e1eb-11eb-9af6-95e96b81231a.png)
To test this dag, I wanted to backfill data starting from the 1st game of the 2021 Stanley Cup Finals (which began on 28June2021). After the dag deployed, 5 items appeared in the FACEOFF folder within my S3 bucket. This is expected because this playoff series lasted 5 games.