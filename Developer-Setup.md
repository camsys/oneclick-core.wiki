# How to Set Up 1-Click Locally

1. Install Dependencies (FILL IN)

2. 
```
rake db:create
rake db:migrate
rake db:sample:all
```

# HEROKU NOTES
To get PostGIS running on heroku, had to manually change the DATABASE_URL to start with 'postgis' rather than 'postgres', as per: https://groups.google.com/forum/#!msg/rgeo-users/SDRhEeMZLWc/nue2sFRV6qwJ