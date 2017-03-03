# How to Set Up 1-Click Locally

1. Install Dependencies (FILL IN)

2. Create County and Zipcode tables:

```shp2pgsql -a county.shp counties | psql -d <databasename> -U <username>```

```shp2pgsql -a zipcode.shp zipcodes | psql -d <databasename> -U <username>```
