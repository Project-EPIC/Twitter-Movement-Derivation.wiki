Descriptions of each of the datasets that have been processed.

### 1. Sandy Zone A Contextual Users
 - All Users (~1.2k) http://epic-analytics.cs.colorado.edu:9000/chime/movement-derivation/sandy_zone_a_contextual/
 - GeoVulnerable (~118) [Google Drive](https://docs.google.com/spreadsheets/d/1MvuhE3fb4cyMOs_mAbR4oGNWTS-feSIZpK-8zzzsum4/edit#gid=0) with calculated home location IN ZONE A.

**Process**:
[GeoCollection of Users (~3M)](http://epic.cs.colorado.edu/Twitter-Movement-Derivation/dataset#9.62/40.7219/-73.9028) >> Has tweet in Zone A (~23K)>> Is cluster-able (~8K)>> Has calculable home location (~1.2K)>> Full Contextual Streams from August thru November

Zone A Users (A user with a tweet in Zone A) -- subset of Geovulnerable are in this list): 

     /data/chime/geo/zone_a_users_stage_2_temporal_clusters_with_home

### 2. Sandy New Jersey Contextual Users

Geovulnerable New Jersey Users (as identified by arbitrary coastal outline (~331 users) are all available here: 

    /data/chime/geo/sandy_new_jersey_geovulnerable_contextual_stage2/



### 3. Matthew (Various Counties)
Local Path: `/data/chime/geo/matthew`