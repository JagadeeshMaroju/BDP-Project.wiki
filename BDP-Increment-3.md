## Dataset:
We are collecting twitter data using Twitter batch API using twitter developer account credentials with Republicans and Democrats as keywords. All tweets are in CSV format. We collected about 3 million tweets which is about 450 Megabytes. It has various information about a tweet like user_description, user_location, coordinates, user_name, user_created, user_followers(follower_id, created), retweet_count, polarity, subjectivity. We are collecting using batch API and able to download 4kb per second in which we are filtering for keywords like Democrat supporters, Republican supporters.

## Detail design of features:

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/blockDiagram.jpg)

We have created a account in Twitter Developers API, then we got API tokens and credentials with which we downloaded the tweets using tweetpy and twitter streaming API in python and stored tweets into sqlite db.Imported the queries into csv file using python. Collected around 4 million tweets. Imported the csv file into HDFS. Visualized the csv data file in Hue. Processed the dataset using Hue by creating database& database table in hue and implemented various queries to get specific information on tweets. For next phases we are going to Implement solr& lucene on the data, create spark dataframes on CSV file and implement various transformations and actions on dataframes. We are also going to implement Spark sql, and query the data from dataframe.
we will implement sentiment analysis on the data.

## Analysis of Increment-1:

We have created a account in Twitter Developers API, then we got API tokens and credentials with which we downloaded the tweets using tweetpy and twitter streaming API in python and stored tweets into sqlite db.Imported the queries into csv file using python. Collected around 4 million tweets. Imported the csv file into HDFS. Visualized the csv data file in Hue. Processed the dataset using Hue by creating database& database table in hue and implemented various queries to get specific information on tweets.

## Implementation:

### Collect tweets:

* Got developer access from twitter, then created an app to use their APIs.

* Using tweepy and twitter streaming API collected tweets in python and below is the code.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Collect_Tweets_1.PNG)


![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Collect_Tweets_2.PNG)

* After storing the tweets into sqlite db importing them into csv file using below code.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Import_Tweets.PNG)

* Collected around 4 million tweets.

* Imported the file into hdfs.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/HDFS.png)

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/HDFS%201.png)

* Created a database and database table in hive and loaded the data into hive table.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Hive%201.png)


* Viewing data table in Hive.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Hive%202.png)

* Querying data from Hive Table:

**Query 1:**
1.Basic query: total number of tweets using aggregate function

* Select count(*) from tweets

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Hive%20query%201.png)

2.Number of  positive tweets for republic party using polarity of sentimental analysis
  
select count(*) from tweets where text like "%Republican%" or text like '%Republics%' or text like '%GOP%' and polarity>0.5;

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Query%202.png)

3.Count of positive tweets on democrats using polarity of sentimental analysis object.
select count(*) from tweets where text like "%democratic%" or text like "%Democrats%" and polarity>0.5;

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Query%203.png)


4.Tweets which contains text of US president trump and with positive.

select count(*) from tweets where text like "%trump%" and polarity>0.5;

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Query%204.png)

5.Count of tweets which are subjective towards democrats.

select count(*) from tweets where text like "%democratic%" or text like "%Democrats%" and subjectivity=1;

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Query%205.png)

6.Details of tweet which has highest retweet count
select text,user_location,polarity,subjectivity,retweet_count as ct from tweets order by ct desc limit 1;

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Query%206.png)

7.User which has highest follower
select user_name,user_followers from tweets order by user_followers desc limit 1;

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Query%207.png)


8.Tweet by US president Donald Trump

Select count(*) from tweets where user_name like “%Donald J. Trump%”

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Query%208.png)

## Project Management:

### Implementation status report:

### Work Completed:

* Twitter data batch download & documented his part-Jagadeesh Maroju
* Data Cleanup and project implementation plan & documented his part- Paul Gomes
* HDFS import and Hue Visualization and Hive import & documented his part- Hari Raju
* Hive Queries and report- Praveen Poluri

### Work to be completed:

* Loading data into solr and implement queries on the data in solr.
* create spark dataframes on CSV file and implement various transformations and actions on dataframes. 
* We are also going to implement Spark sql, and query the data from dataframe.
* we will implement sentiment analysis on the data.

### References:

* https://towardsdatascience.com/twitter-data-collection-tutorial-using-python-3267d7cfa93e
* https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-hdfs/HDFSCommands.html
* https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.1.0/migrating-data/content/hive_moving_data_from_hdfs_to_hive.html



## Analysis of Increment-2:

We have created a account in Twitter Developers API, then we got API tokens and credentials with which we downloaded the tweets using tweetpy and twitter streaming API in python and stored tweets into sqlite db.Imported the queries into csv file using python. Collected around 4 million tweets. Imported the JSON file into HDFS. Visualized the csv data file in Hue. Processed the dataset using Hue by creating database& database table in hue and implemented various queries to get specific information on tweets.
Dataset URL:[tweet-data](https://drive.google.com/ope## Analysis of Increment-1:

We have created a account in Twitter Developers API, then we got API tokens and credentials with which we downloaded the tweets using tweetpy and twitter streaming API in python and stored tweets into sqlite db.Imported the queries into csv file using python. Collected around 4 million tweets. Imported the csv file into HDFS. Visualized the csv data file in Hue. Processed the dataset using Hue by creating database& database table in hue and implemented various queries to get specific information on tweets.

## Implementation:

### Collect tweets:

* Got developer access from twitter, then created an app to use their APIs.

* Using tweepy and twitter streaming API collected tweets in python and below is the code.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Collect_Tweets_1.PNG)


![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Collect_Tweets_2.PNG)

* After storing the tweets into sqlite db importing them into csv file using below code.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Import_Tweets.PNG)

* Collected around 4 million tweets.

* Imported the file into hdfs.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/HDFS.png)

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/HDFS%201.png)

* Created a database and database table in hive and loaded the data into hive table.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Hive%201.png)


* Viewing data table in Hive.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Hive%202.png)

* Querying data from Hive Table:

**Query 1:**
1.Basic query: total number of tweets using aggregate function

* Select count(*) from tweets

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Hive%20query%201.png)

2.Number of  positive tweets for republic party using polarity of sentimental analysis
  
select count(*) from tweets where text like "%Republican%" or text like '%Republics%' or text like '%GOP%' and polarity>0.5;

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Query%202.png)

3.Count of positive tweets on democrats using polarity of sentimental analysis object.
select count(*) from tweets where text like "%democratic%" or text like "%Democrats%" and polarity>0.5;

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Query%203.png)


4.Tweets which contains text of US president trump and with positive.

select count(*) from tweets where text like "%trump%" and polarity>0.5;

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Query%204.png)

5.Count of tweets which are subjective towards democrats.

select count(*) from tweets where text like "%democratic%" or text like "%Democrats%" and subjectivity=1;

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Query%205.png)

6.Details of tweet which has highest retweet count
select text,user_location,polarity,subjectivity,retweet_count as ct from tweets order by ct desc limit 1;

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Query%206.png)

7.User which has highest follower
select user_name,user_followers from tweets order by user_followers desc limit 1;

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Query%207.png)


8.Tweet by US president Donald Trump

Select count(*) from tweets where user_name like “%Donald J. Trump%”

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/Query%208.png)

## Project Management:

### Implementation status report:

### Work Completed:

* Twitter data batch download & documented his part-Jagadeesh Maroju
* Data Cleanup and project implementation plan & documented his part- Paul Gomes
* HDFS import and Hue Visualization and Hive import & documented his part- Hari Raju
* Hive Queries and report- Praveen Poluri

### Work to be completed:

* Loading data into solr and implement queries on the data in solr.
* create spark dataframes on CSV file and implement various transformations and actions on dataframes. 
* We are also going to implement Spark sql, and query the data from dataframe.
* we will implement sentiment analysis on the data.

### References:

* https://towardsdatascience.com/twitter-data-collection-tutorial-using-python-3267d7cfa93e
* https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-hdfs/HDFSCommands.html
* https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.1.0/migrating-data/content/hive_moving_data_from_hdfs_to_hive.html
n?id=18jn55iiWOOTp_1r_dPYG3PGkuSUxWnTp)

## Implementation of increment-2:

## Query Execution and Results:

### Executed and visualized totally 10 queries. 


### Query result in table form :
Executed and visualized totally 10 queries. 

### All the spark sql queries for visualization are in one python file as shown : 

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Queries%20Code.png)

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Queries%20Code%201.png)

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Queries%20Code%202.png)

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Queries%20Code%203.png)

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Queries%20Code%204.png)


1). Tweets originated from Different sources using Pie Chart.

Query result in table form :

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%201%20Result%20Data.png)

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%201%20Visualization.png)
2) Query to display the Republicans with different ranges of polarity score using “Area plot”.

Result:

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%202%20Result%20Data.png)

Sentimental Analysis using TextBlob:

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%202%20Visualization.png)

3). Tweets with 100% positivity( i.e polarity = 1) among Republicans and Democratic’s using 
“Bar Chart”

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%203%20Result%20Data.png)

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%203%20Visualization.png)

4). Tweets collected from different languages using “Area plot”

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%204%20Result%20Data.png)

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%204%20Visualization.jpg)

5). Top 5 Countries with Highest number of Tweets using “Area Code”

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%205%20Result%20Data.png)

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%205%20Visualization.png)

6). Comparing the Polarity of Tweets for Joe and Trump using “Line Graph”

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%206%20Result%20Data.png)

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%206%20Visualization.png)

7). Top 5 Users with highest number of tweets from the collected data .

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%207%20Result%20Data.png)

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%207%20Visualization.png)

8). Top 5 users with maximum number of followers using “Line Graph”

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%208%20Result%20Data.png)

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%208%20Visualization.png)

9). Subjective tweets of Democratic and Republicans parties.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%209%20Result%20Data.png)

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%209%20Visualization.png)

10). Top 5 states in United states with highest number of tweets.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%2010%20Result%20Data.png)

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Phase%202-%20Spark%20DF%20Visualization/Documentation/Query%2010%20Visualization.png)

## Project Management:

### Implementation status report:

### Work Completed:

* Twitter data batch download & documented his part-Jagadeesh Maroju
* Data Cleanup and project implementation plan & documented his part- Paul Gomes
* HDFS import and Hue Visualization and Hive import & documented his part- Hari Raju
* Hive Queries and report- Praveen Poluri
* create spark dataframes on CSV file and implement various transformations and actions on dataframes.
* implemented Spark sql queries and visualized the data queried.
* Implemented Sentimental analysis using textbolb and visualized the results using Flask
* Created a web application to view the visualizations.

### Work to be completed:

* Loading data into solr and implement queries on the data in solr.

### References:

* https://towardsdatascience.com/twitter-data-collection-tutorial-using-python-3267d7cfa93e
* https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-hdfs/HDFSCommands.html
* https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.1.0/migrating-data/content/hive_moving_data_from_hdfs_to_hive.html


## Increment-3:

## Solr

### Introduction:

In this section I imported the collected tweets data into solr and performed solr query. Collected data had so many extra fields and it was also raw data. As a result, I cleaned the data before importing it to solr.

###  Data cleaning
I read the json file of all the collected tweets and created a csv file with the necessary columns and data. New csv file have the following columns regarding a tweet - created_at, id, text, source, user_name, user_location, user_followers_count, user_friends_count, user_favourites_count, user_statuses_count, quote_count, reply_count, retweet_count, favorite_count.
![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Solr%20Query/Documentation/2.PNG)

### Solr query: 
* We created schema config using `solrctl instancedir --generate /tmp/solrTweets` command.
* We edited the schema and created new fieldTypes for all the columns I have in the dataset.
* We uploaded the contents of instance directory to zookeeper using `solrctl instancedir --create solrTweets /tmp/solrTweets`
* We created a new collection using `solrctl instancedir --create solrTweets`
* We imported the data into solr collection using curl command. `curl 'http://localhost:8983/solr/solrTweets/update?commit=true' --data-binary @tweets.csv -H 'Content-type:application/csv'`
![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Solr%20Query/Documentation/1.PNG)

**Queries**

1.  Top 10 users with the most followers 

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Solr%20Query/Documentation/q1.PNG)

2. Top 10 users in the USA with most status count
 
![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Solr%20Query/Documentation/q2.PNG)

3. Top 50 users in the USA with most friends

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Solr%20Query/Documentation/q3.PNG)

4. Users who teweeted about democarts 

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Solr%20Query/Documentation/q4.PNG)

5. Uesrs who tweeted about republicans

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Solr%20Query/Documentation/q5.PNG)

## Graphframes:

* Imported all the dependencies needed for graphframes and Pyspark.

* Created Spark, SqlContext by importing required libraries.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/MLib/spark-sql-context-create.JPG)

* Created a dataframe on the twitter data extracted using dataframe reader API and registered a temptable on the dataframe, for Schema so that we can transform, extract the data to create new dataframes using SQL on dataframes. Displayed all the attributes of data extracted using head() of dataframe API.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/MLib/df-create-register-temp-table-head.JPG)

* Created vertices for the graphframe using id and user_description columns from the dataframe created on the twitter_data file.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/MLib/Vertices-Create.JPG)

* Created Edges for the graph using username as source and user_followers as destination from the dataframe created on the twitter_data file.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/MLib/Edges-Create.JPG)

* Imported the libraries required to create a graphframe, Created a graphframe using the vertices, edges created using the GraphFrame function.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/MLib/Graph-Frame-Create.JPG)

* Displayed the graph vertices created using show() of graphframes API.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/MLib/Graph-Frame-Vertices.JPG)

* Displayed the graph Edges using show() of Graphframe API.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/MLib/Graph-Edges-Create.JPG)

* Calculated indegree using inDegree API of graphframe and displayed using show().

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/MLib/Graph-InDegree.JPG)

* Calculated outdegree using outDegree API of graphframe and displayed using show().

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/MLib/Graph-Out-Degree.JPG)

* Calculated triangle count using trianglecount() of Graphframes and showed the triangle count.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/MLib/Graph-Triangle-Count.JPG)

* Calculated pagerank for graphframe created and displayed it.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/MLib/Page-Rank.JPG)

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/MLib/Page-Rank-Vertices.JPG)

* Saved the graphframes vertices as a parquet file in a vertices folder using write.Parquet() of spark.
* similarly saved graphframe edges as a parquet file in a edges folder using write.Parquet() of spark.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/MLib/Saving-Graph-as-Parquet.JPG)

* Assigned labels for the id column of the graphframe using labelpropagation() , These labels can be used for classification in Machine Learning.

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/Images/MLib/Label-Propagation.JPG)

## Project Management:

### Implementation status report:

### Work Completed:

* Twitter data batch download & documented his part-Jagadheesh Maroju
* Data Cleanup and project implementation plan & documented his part- Paul Gomes
* HDFS import and Hue Visualization and Hive import & documented his part- Bollepalli Sai Prasad Raju
* Hive Queries and report- Praveen Poluri
* create spark dataframes on CSV file and implement various transformations and actions on dataframes.- Jagadheesh Maroju
* implemented Spark sql queries and visualized the data queried. - Jagadheesh Maroju
* Implemented Sentimental analysis using textbolb and visualized the results using Flask- Bollepalli Sai Prasad Raju
* Created a web application to view the visualizations. - Bollepalli Sai Prasad Raju
* Loaded data into solr and implemented queries on the data in solr. - Paul Gomes
* Created Dataframes and Graphframes on the twitter data, implemented various features of Graphframes. - Praveen Poluri

## Contributions:

*Jagadheesh Maroju -25%
* Bollepalli Sai Prasad Raju-25%
* Gomes Paul – 25%
* Poluri Praveen-25%


## Conclusion:

Collected Twitter data using hashtags #Democrats, #Republicans and loaded into hadoop and ran hive queries to get information on particular topic, exported tweets file to solar and queried using it, implemented sentimental analysis, built dataframes on the data, queried using sparksql, created graphs on the datframes and implemented various operations using Graphframes.

## References:

* https://lucene.apache.org/solr/resources.html#tutorials
* https://databricks.com/blog/2016/03/03/introducing-graphframes.html
* https://towardsdatascience.com/graphframes-in-jupyter-a-practical-guide-9b3b346cebc5



