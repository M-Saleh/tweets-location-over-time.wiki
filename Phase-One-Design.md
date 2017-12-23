* ### Input : list of keywords.
* ### Output: records for tweets location and date in a schema : id, latitude, longitude, dateTime.
* This output will be used by visualization tool to animate tweets location by dateTime (as a time-series).

# Phase One Design
![Design](http://m-saleh.github.io/images/tweets%20location%20over%20time.png)


## Twitter Stream
Start Pulling tweets for a given list of keywords and push on pub/sub new-tweet channel.

## Archiver
Listen to new-tweet channel and store these tweets in DB (may be just file for now!).

## Stats Manager
Listen to new-tweet channel to get attribute from the tweet to process the required stat (location in first phase).

## TweetLocation Extractor
Most of tweets are not geo-tagged with latitude and longitude (~ 8% only has exact lat&lng).
BUT, many tweets has location by city, country or area. Also, if tweet has no any location, can we get it from user's bio?? user's location? tweet itself ?? Lets see! :)