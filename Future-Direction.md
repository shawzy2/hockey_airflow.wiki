# Future Direction
Having software that automates data scraping from APIs reduces friction in analysts' workflows by updating their data sources with new data as it becomes available. 

With our data being stored in S3, we have flexibility in what we do next. We might wish to query data using Athena to report simple analytics such as faceoff percentages. Or we may wish to pull data into a jupyter notebook to develop more complex mathematical models. 

Whatever the next course of action may be, we also have the ability to automate analytics and model training inside our Apache Airflow framework. Once analysts/scientists are finished developing their metrics/models, we can plug them into our DAG and receive their results as soon as new data becomes available.

Potential Enhancements
* Migrate Apache Airflow from Docker to AWS
  * Doing this will eliminate the need to run Docker on local machines to update datasets. Therefore, reliability will be increased (DAG runs will not be reliant on me booting up a Docker instance)
* Write guides for pulling data from S3 into Jupyter notebook
* Create ETL to transform data into format that is queryable by Athena
  * Athena allows for SQL-like queries on S3 data—a capability that can enable fast analytics to be run on datasets

_More to come!_
