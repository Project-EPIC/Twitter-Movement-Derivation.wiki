Movement Derivation
----

### Concept
Can we identify evacuation / shelter-in-place behavior easier with geo-tagged Twitter activity.

### Validity / Trustworthiness
Of all the data we've looked at, I've identified a trend change in who is posting geo-located information (and how). Hurricane Sandy saw mostly younger people on Twitter posting from within Twitter with the geotag.

Hurricanes Matthew and Harvey/Irma/Maria (HIM) see a different practice altogether: `geolocation`. I define this as the difference between having a "geotag" like a latitude and longitude and instead locating to the nearest _location_ that means something to people. This makes sense from an indexing/marketing perspective for textual searches as oppose to spatial queries.  As such, we have a lot of tweets from "Miami Beach" in the Irma collection or "Pearland, TX" in the Harvey collection.

### Why it's hard and not working well anymore
- People geo-tag differently, the platforms have changed dramatically.

[Hurricane Sandy Example 1](http://tweetsonamap.com/evacuation/?root=http://epic-analytics.cs.colorado.edu:9001/NEW/NYC_ZONEA/&user=KevyKevsaunders#14/40.6431/-74.0993) [2](http://tweetsonamap.com/evacuation/?root=http://epic-analytics.cs.colorado.edu:9001/NEW/NYC_ZONEA/&user=LaLaHearts#14/40.5862/-73.9315)

- Geotags are no longer trustworthy

http://tweetsonamap.com/evacuation/events/#3.42/26.94/-81.47

#### [Big Bad Fisher](http://tweetsonamap.com/evacuation/?root=http://epic-analytics.cs.colorado.edu:9001/NEW/HARVEY2/&user=BigBadFisher#10.33/29.5931/-95.3950)
This user's geolocated activity appears to be exclusively cross-posted from the `untapped` app which allows people to log the beers that they drink. Therefore, he has discrete clusters at specific places (like 4square). I believe, however, that he has tagged his house as "The Fishtank" He logs beers he drinks at home there and the clustering algorithm agrees.

#### [Scout_Explore](http://www.tweetsonamap.com/evacuation/?root=http://epic-analytics.cs.colorado.edu:9001/NEW/HARVEY2/&user=Scout_Explore)
This user's home location is not actually a home, but rather the town called "Iowa Colony, Texas". This is IN the evacuation zone, however. They appear to shelter-in-place, but it is difficult to tell, they may just be tagging things in the area.

## The Processing Pipeline
The evacuation inspection tool, [tweetsonamap.com/evacuation/](http://tweetsonamap.com/evacuation/) is the 4th iteration of an exploratory tool that I've worked on for this work.

Getting the tweets into this tool goes like this:

1. Get Tweets
2. Organize tweets into a `geojson`. This scales for both contextual streams as well as single-user information.
3. Using Node to do the geospatial clustering calculations to clean the tweets.

### Other Visualization Examples
1. [Contextual Stream from Sandy](http://tweetsonamap.com/evacuation/?root=http://epic-analytics.cs.colorado.edu:9001/NEW/NYC_ZONEA/&user=LaLaHearts#14/40.5862/-73.9315)
1. [Contextual Plus from Sandy](http://tweetsonamap.com/evacuation/index.html?user=linmuemuse&root=https://s3-us-west-1.amazonaws.com/movement-derivation/cdn/NEW/REDHOOK-PLUS/#14/40.6820/-73.9982)

