# Solr

## Introduction

In this section I imported the collected tweets data into solr and performed solr query. Collected data had so many extra fields and it was also raw data. As a result, I cleaned the data before importing it to solr.

###  Data cleaning
I read the json file of all the collected tweets and created a csv file with the necessary columns and data. New csv file have the following columns regarding a tweet - created_at, id, text, source, user_name, user_location, user_followers_count, user_friends_count, user_favourites_count, user_statuses_count, quote_count, reply_count, retweet_count, favorite_count.
![](https://github.com/JagadeeshMaroju/BDP-Project/blob/master/Solr%20Query/Documentation/2.PNG)

### Solr query 