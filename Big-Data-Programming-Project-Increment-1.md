## Dataset:
We are collecting twitter data using Twitter batch API using twitter developer account credentials with Republicans and Democrats as keywords. All tweets are in CSV format. We collected about 3 million tweets which is about 450 Megabytes. It has various information about a tweet like user_description, user_location, coordinates, user_name, user_created, user_followers(follower_id, created), retweet_count, polarity, subjectivity. We are collecting using batch API and able to download 4kb per second in which we are filtering for keywords like Democrat supporters, Republican supporters.

## Detail design of features:

We have created a account in Twitter Developers API, then we got API tokens and credentials with which we downloaded the tweets using tweetpy and twitter streaming API in python and stored tweets into sqlite db.Imported the queries into csv file using python. Collected around 4 million tweets. Imported the csv file into HDFS. Visualized the csv data file in Hue. Processed the dataset using Hue by creating database& database table in hue and implemented various queries to get specific information on tweets. For next phases we are going to Implement solr& lucene on the data, create spark dataframes on CSV file and implement various transformations and actions on dataframes. We are also going to impment Spark sql, and query the data from dataframe.
we will implement sentiment analysis on the data.

## Analysis of Increment-1:

We have created a account in Twitter Developers API, then we got API tokens and credentials with which we downloaded the tweets using tweetpy and twitter streaming API in python and stored tweets into sqlite db.Imported the queries into csv file using python. Collected around 4 million tweets. Imported the csv file into HDFS. Visualized the csv data file in Hue. Processed the dataset using Hue by creating database& database table in hue and implemented various queries to get specific information on tweets.

## Implementation:



