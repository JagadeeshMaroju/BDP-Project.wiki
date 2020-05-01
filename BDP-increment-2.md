## Dataset:
We are collecting twitter data using Twitter batch API using twitter developer account credentials with Republicans and Democrats as keywords. All tweets are in CSV format. We collected about 3 million tweets which is about 450 Megabytes. It has various information about a tweet like user_description, user_location, coordinates, user_name, user_created, user_followers(follower_id, created), retweet_count, polarity, subjectivity. We are collecting using batch API and able to download 4kb per second in which we are filtering for keywords like Democrat supporters, Republican supporters.

## Detail design of features:

![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Documentation/blockDiagram.jpg)

We have created a account in Twitter Developers API, then we got API tokens and credentials with which we downloaded the tweets using tweetpy and twitter streaming API in python and stored tweets into sqlite db.Imported the queries into csv file using python. Collected around 4 million tweets. Imported the csv file into HDFS. Visualized the csv data file in Hue. Processed the dataset using Hue by creating database& database table in hue and implemented various queries to get specific information on tweets. For next phases we are going to Implement solr& lucene on the data, create spark dataframes on CSV file and implement various transformations and actions on dataframes. We are also going to implement Spark sql, and query the data from dataframe.
we will implement sentiment analysis on the data.

## Analysis of Increment-2:

We have created a account in Twitter Developers API, then we got API tokens and credentials with which we downloaded the tweets using tweetpy and twitter streaming API in python and stored tweets into sqlite db.Imported the queries into csv file using python. Collected around 4 million tweets. Imported the JSON file into HDFS. Visualized the csv data file in Hue. Processed the dataset using Hue by creating database& database table in hue and implemented various queries to get specific information on tweets.
Dataset URL:[tweet-data](https://drive.google.com/open?id=18jn55iiWOOTp_1r_dPYG3PGkuSUxWnTp)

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
