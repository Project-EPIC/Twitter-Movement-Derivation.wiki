Stage 1 Processing clusters, calculates speeds, and writes out `<username>.geojson` files.

For the latest Hurricane Sandy data, these files are stored in `/data/geo2/PROCESSED/<state>/<zone>_Stage2`

Users are excluded in this step if they are not clusterable.

Current parameters for clustering are:

| Points  |   Distance |
|---------|------------|
| 5       | 200 Meters |
