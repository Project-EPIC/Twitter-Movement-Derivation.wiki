The Location of the Datasets
============================

### Sandy Keyword Tweets

1. There were 260k geotagged tweets that project EPIC collected in the Keyword collection during the storm.
  - Location: ```/big_data/sandy/keyword_geo/*.json```
  - Format: ```FullTweet```    

2. There are 22M keyword tweets that were collected during the storm.
  - Location: ```/big_data/sandy/keyword_tweets/*.json```
  - Format: Nearly ```FullTweet```; Exported from Mongo, so created_at = ```{ $date : Milliseconds_Since_Epoch }```
