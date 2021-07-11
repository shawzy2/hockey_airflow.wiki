# Installation Guide
This guide includes the steps I took to install the necessary software to run Apache Airflow locally. 
We will be following the [official guide](https://airflow.apache.org/docs/apache-airflow/stable/start/docker.html) posted on the Apache Airflow website.
For reference, I am using a 2020 16” Macbook Pro, intel i7, with 16gb ram. 

## Prerequisites:
* Install [Docker](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/install/) (on mac, Docker Compose comes with regular Docker installation)
* Have an AWS account or [create one](https://aws.amazon.com/account/)
* Have a code editor installed on your computer (I use [VSCode](https://code.visualstudio.com/))

## Cloning Repo and Environment Setup
* Navigate to a convenient folder in your directory
* Run `git clone https://github.com/shawzy2/hockey_airflow.git`
* There are 2 additional directories that need to be created in order to satisfy Airflow’s dependency checks. Run `mkdir ./logs ./plugins`
* Prepare your environment. Run `echo -e "AIRFLOW_UID=$(id -u)\nAIRFLOW_GID=0" > .env`
* Lastly, initialize Airflow databases. Run `docker-compose up airflow-init`

## Running Airflow
Airflow can be launched through command prompt or docker desktop. Command prompt instructions can be found [here](https://airflow.apache.org/docs/apache-airflow/stable/start/docker.html#running-the-cli-commands). However, I think using docker desktop is simpler.
* Open docker desktop
* Find the app where your code was initialized
* Click the play button in the top right corner
![docker ui](https://user-images.githubusercontent.com/19720687/125184081-f55b5d80-e1e8-11eb-8d8e-d0ad9ccf6b98.png)
* Hover over the container called ‘hockey_airflow_webserver1’ and click the icon labeled ‘OPEN IN BROWSER’ or open a web browser and navigate to http://localhost:8080/
![dags-view-1](https://user-images.githubusercontent.com/19720687/125184083-f5f3f400-e1e8-11eb-8323-38cbec3507a7.png)
* The UI will open in your browser. You should expect to only see the 'nhl_scrape' dag. 

**_IMPORTANT_**: In the image above, the dag, ‘nhl_scrape’, is toggled in the ‘On’ mode. However, at this point, your screen will show this dag toggled off. Do not turn the dag on until you follow the steps in the Developer’s guide. We still need to give instructions to tell our software where to store data and how many days to backfill

## AWS Setup
In order to have our data in a centralized location, we must deploy an S3 bucket from our AWS account. At some point, I would like to wrap this step into a [cdk](https://aws.amazon.com/cdk/) package...but for now, follow these steps to set up your storage location.
* Login to the [AWS console](https://aws.amazon.com/console/)
* In the Services drop down menu, navigate to S3
* In the upper right portion of the screen, click the button labeled ‘Create Bucket’
* Type in a name for your bucket (I used ‘nhl-api-scraper-test’) and leave all other settings as is.  Scroll to bottom and click ‘Create Bucket’
* Now we must create folders. At a minimum, use the ‘Create folder’ button and create folders for each event type like I have done below (**_NOTE_**: it is important to match the exact names and capitalization as I have shown below)
![s3-console](https://user-images.githubusercontent.com/19720687/125184084-f68c8a80-e1e8-11eb-9b0f-933e8e2394b4.png)

Next, we must create an IAM user with S3 permissions.
* In the Services drop down menu, navigate to IAM
* In the dashboard, under the ‘IAM resources’ section, click on ‘Users’
* Click ‘Add user’ button
* Generate a random user name and check the box for ‘Programmatic access’, click next
* On the set permissions page, click the box that reads ‘Attach existing policies directly’ In the filter policies text box, type ‘s3’. Check the box for the policy named ‘AmazonS3FullAccess’. Click next
![iam-console](https://user-images.githubusercontent.com/19720687/125184085-f68c8a80-e1e8-11eb-89eb-84d00f86c8a1.png)
* Click next until you are able to create the user. Once user is created, on the navigation bar on the left side of the screen, click ‘Users’
* Click on the user you just created
![iam-console2](https://user-images.githubusercontent.com/19720687/125184087-f7252100-e1e8-11eb-8739-a1b07e507385.png)
* Click the ‘Security credentials tab’. Click the button labeled ‘Create access key’. A pop-up window will appear, write these credentials down...we will need them later

