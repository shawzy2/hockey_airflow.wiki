### Installation Guide
This guide includes the steps I took to install the necessary software to run Apache Airflow locally. 
We will be following the [official guide](https://airflow.apache.org/docs/apache-airflow/stable/start/docker.html) posted on the Apache Airflow website.
For reference, I am using a 2020 16” Macbook Pro, intel i7, with 16gb ram. 

##### Prerequisites:
* Install [Docker](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/install/) (on mac, Docker Compose comes with regular Docker installation)
* Have an AWS account or [create one](https://aws.amazon.com/account/)
* Have a code editor installed on your computer (I use [VSCode](https://code.visualstudio.com/))

##### Cloning Repo and Environment Setup
* Navigate to a convenient folder in your directory
* Run `git clone https://github.com/shawzy2/hockey_airflow.git`
* There are 2 additional directories that need to be created in order to satisfy Airflow’s dependency checks. Run `mkdir ./logs ./plugins`
* Prepare your environment. Run `echo -e "AIRFLOW_UID=$(id -u)\nAIRFLOW_GID=0" > .env`
* Lastly, initialize Airflow databases. Run `docker-compose up airflow-init`

##### Running Airflow
Airflow can be launched through command prompt or docker desktop. Command prompt instructions can be found [here](https://airflow.apache.org/docs/apache-airflow/stable/start/docker.html#running-the-cli-commands). However, I think using docker desktop is simpler.
Open docker desktop
Find the app where your code was initialized
Click the play button in the top right corner
