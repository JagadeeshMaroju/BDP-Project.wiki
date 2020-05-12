## Solr

## Introduction

In this section I imported the collected tweets data into solr and performed solr query. Collected data had so many extra fields and it was also raw data. As a result, I cleaned the data before importing it to solr.

###  Data cleaning
I read the json file of all the collected tweets and created a csv file with the necessary columns and data. New csv file have the following columns regarding a tweet - created_at, id, text, source, user_name, user_location, user_followers_count, user_friends_count, user_favourites_count, user_statuses_count, quote_count, reply_count, retweet_count, favorite_count.
![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Solr%20Query/Documentation/2.PNG)

### Solr query 
* I created schema config using `solrctl instancedir --generate /tmp/solrTweets` command.
* I edited the schema and created new fieldTypes for all the columns I have in the dataset.
* I uploaded the contents of instance directory to zookeeper using `solrctl instancedir --create solrTweets /tmp/solrTweets`
* I created a new collection using `solrctl instancedir --create solrTweets`
* I imported the data into solr collection using curl command. `curl 'http://localhost:8983/solr/solrTweets/update?commit=true' --data-binary @tweets.csv -H 'Content-type:application/csv'`
![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Solr%20Query/Documentation/1.PNG)

**Queries**
1.  Top 10 users with the most followers 
![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Solr%20Query/Documentation/q1.PNG)
1. Top 10 users in the USA with most status count 
![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Solr%20Query/Documentation/q2.PNG)
1. Top 50 users in the USA with most friends
![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Solr%20Query/Documentation/q3.PNG)
1. Users who teweeted about democarts 
![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Solr%20Query/Documentation/q4.PNG)
1. Uesrs who tweeted about republicans
![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Solr%20Query/Documentation/q5.PNG)
