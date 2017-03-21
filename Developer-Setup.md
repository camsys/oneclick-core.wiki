# How to Set Up 1-Click Locally

1. Install Dependencies (FILL IN)

2. Create County and Zipcode tables:

```
shp2pgsql -a county.shp counties | psql -d <databasename> -U <username>
shp2pgsql -a zipcode.shp zipcodes | psql -d <databasename> -U <username>
```

Rake db:create
Load Landmarks

```
rake db:sample:all
```

To get PostGIS running on heroku, had to manually change the DATABASE_URL to start with 'postgis' rather than 'postgres', as per: https://groups.google.com/forum/#!msg/rgeo-users/SDRhEeMZLWc/nue2sFRV6qwJ