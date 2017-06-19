# How to Set Up 1-Click Locally

1. Install Dependencies 

postgres
ruby 2.4.0
git


2. 
```
rake db:create
rake db:migrate
rake db:sample:all
```

# Heroku Notes

You'll need to set up a paid (Standard 0 or higher) Heroku server in order to run PostGIS. https://devcenter.heroku.com/articles/upgrading-heroku-postgres-databases#upgrade-with-pg-copy-default

To get PostGIS running on heroku, manually change the DATABASE_URL to start with 'postgis' rather than 'postgres', as per: https://groups.google.com/forum/#!msg/rgeo-users/SDRhEeMZLWc/nue2sFRV6qwJ

Follow these instructions to get RGeo working on Heroku: http://www.diowa.com/blog/heroku/2016/02/26/using-rgeo-with-geos-on-heroku

For logo upload, have to set up AWS environment variables on Heroku: `AWS_ACCESS_KEY_ID`, `AWS_BUCKET`, and `AWS_SECRET_ACCESS_KEY`.