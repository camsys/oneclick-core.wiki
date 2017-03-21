# How to Set Up 1-Click Locally

1. Install Dependencies (FILL IN)

2. 
```
rake db:create
rake db:migrate
rake db:sample:all
```

# Heroku Notes
To get PostGIS running on heroku, had to manually change the DATABASE_URL to start with 'postgis' rather than 'postgres', as per: https://groups.google.com/forum/#!msg/rgeo-users/SDRhEeMZLWc/nue2sFRV6qwJ

For logo upload, have to set up AWS environment variables on Heroku: `AWS_ACCESS_KEY_ID`, `AWS_BUCKET`, and `AWS_SECRET_ACCESS_KEY`.