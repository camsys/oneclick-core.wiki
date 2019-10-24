These steps will walk you through setting up a new instance of Oneclick-Core (OCC) on Heroku.  When you are done, you will have an OCC Heroku app with a connection to an OTP server, an AWS S3 for storing images, email, access to the Uber api, access to the TaxiFareFinder API, and a base set of geographies loaded.

What this guide will **not** do is guide you through setting up a front end.  Checkout the various 1-Click user interface guides for info on setting up a front end with OCC.

# Server Setup

This section will create a new Heroku and walk through all the steps need to get it up and running.

## 1. Create a new Heroku App 

Create a new app at heroku.com  In this example, the app will be named _occ-lynx-dev_

## 2. Add the new Heroku instance to you local git config

In order to do this you will need to install the [Heroku Toolbelt](https://devcenter.heroku.com/articles/heroku-cli).

    heroku git:remote -a occ-lynx-dev
    git remote rename heroku occ-lynx-dev

(note: The second line is optional.  This line will rename the remote from heroku to occ-lynx-dev.  This is useful for when you multiple heroku remotes in your .git/config)

## 3. Provision the DB and Push to Code to Heroku

### A. Create a new DB

#### Create a Postgres Standard 0 DB

The PostGIS libraries used by OCC require a Standard 0 database to be installed on your heroku app.

At heroku.com, configure a heroku postgres Standard 0 database and delete the free database that is configured by default new heroku apps.

#### Configure Heroku Environment for the new DB
Provisioning a new DB will take a few minutes.  Once the DB is provisioned, you will see an environment variable for the new DB: e.g., HEROKU_POSTGRESQL_GREEN_URL (Your color will vary)

_hint_: use ```heroku pg:wait -a occ-lynx-dev``` to view the provisioning process.

Create a new environment variable called DATABASE_URL and set its value to the value of HEROKU_POSTGRESQL_GREEN_URL.

Your environment variable should look something like this:

`DATABASE_URL:postgres://u6cr6g1o367pk3:p6c25bf4e1d1381465e7613df8fe86002895fdf9a0ae72ac1abe4f26e02763af3@ec2-34-224-219-91.compute-1.amazonaws.com:5432/dar26udr9vmqd7`

### B. Setup RGeo
These instructions were borrowed from [here](http://www.diowa.com/blog/heroku/2016/02/26/using-rgeo-with-geos-on-heroku).

#### i. Create extension PostGIS

Open a postgres console to your new database.  

    heroku pg:psql -a occ-lynx-dev

Once the database connection is open, create the PostGIS extension.

    create extension postgis;

Once the extension is created, exit.

    \q

#### ii. Add the Buildpacks needed to run rgeo.  

Run the following commands to add buildpacks to your Heroku app.

    heroku buildpacks:set https://github.com/diowa/heroku-buildpack-rgeo-prep.git -a occ-lynx-dev
    heroku buildpacks:add https://github.com/peterkeen/heroku-buildpack-vendorbinaries.git -a occ-lynx-dev
    heroku buildpacks:add heroku/ruby -a occ-lynx-dev 
    heroku config:set LD_LIBRARY_PATH=/app/lib -a occ-lynx-dev

#### iii. Push the Code

Push the latest code to Heroku.  Since this is the first time you are pushing, this will also build the gems.

In this example that latest released version is v0.1.0

    git checkout tags/v0.1.0 -b 0.1.0
    git push occ-lynx-dev 0.1.0:master

#### iv. Verify that RGeo was installed.

Open a rails console to your new server and verify that RGeo was installed.

Open a console

    heroku run rails console -a occ-lynx-dev
    
Run the following command and confirm that it returns _true_.

    RGeo::Geos.supported?

If the above does not return true, then purge your cache and force a rebuild.

**Purge Cache**

    heroku repo:purge_cache -a occ-lynx-dev

Note: The above command requires [this plugin](https://github.com/heroku/heroku-repo) to be installed.

**Force a Rebuild**

Create Empty Commit and Push to Heroku Again

    git commit --allow-empty -m "Empty"
    git push occ-lynx-dev 0.1.0:master

Check again to see if RGeo is supported.

### C. Run Migrations

`heroku run rake db:migrate -a occ-lynx-dev`

### D. Seed the DB

`heroku run rake db:seed -a occ-lynx-dev`

### E. Verify that your site is up and running.

In a browser navigate to _occ-lynx-dev.herokuapp.com_ (Or whatever your URL is).

Verify that you can login.

    Email: admin@oneclick.com
    Password: YOURADMINPASSWORD

## 4. Schedule DB Backups

Execute the following command to create nightly backups of the DB.

    heroku pg:backups:schedule DATABASE_URL --at '02:00 America/New_York' --app occ-lynx-dev

## 5. Setup S3
1. Login to Amazon AWS
2. Create a new bucket of the format `<platform>-<project>-<env>`.  For example the LYNX OCC Development bucket will be `occ-lynx-dev`.

Below is a sample bucket policy.  Notice the 2 places that require edits.
```
{
    "Version": "2008-10-17",
    "Id": "Policy1409926334493",
    "Statement": [
        {
            "Sid": "Stmt1409926332894",
            "Effect": "Allow",
            "Principal": {
                "AWS": "<EDIT THIS>"
            },
            "Action": "s3:*",
            "Resource": "arn:aws:s3:::<EDIT THIS>/*"
        }
    ]
}
```

This is what the bucket policy for occ-lynx-dev looks like.
```
{
    "Version": "2008-10-17",
    "Id": "Policy1409926334493",
    "Statement": [
        {
            "Sid": "Stmt1409926332894",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::477349135420:user/dedwards@camsys.com"
            },
            "Action": "s3:*",
            "Resource": "arn:aws:s3:::occ-lynx-dev/*"
        }
    ]
}
```
The "AWS" line should contain the User ARN for someone one the AWS account.  Derek's ARN for the lynx account is: arn:aws:iam::477349135420:user/dedwards@camsys.com

The "Resource" line should be edited to have the bucket name.

### Set Heroku ENVs
Set the following 3 environment variables in Heroku. These AWS_ACCESS_KEY_ID should be generated under the same user represented by the ARN in the previous step.

```
AWS_ACCESS_KEY_ID
AWS_BUCKET
AWS_SECRET_ACCESS_KEY
```
Login to AWS and go to the users page, on the users page click the user who's ARN was used in the previous step. 
Click on the _Security Credentials_ tab and then click on _Create Access Key_
From there you can create an access key and view your secret access key. Set those variables in Heroku.

Now you are ready to upload images to S3.

## 6. Set Time Zone
```
heroku config:set TIME_ZONE="Eastern Time (US & Canada)" -a occ-lynx-dev
```
## 7. Setup Email
Set the following ENV variables under Heroku > Settings > Config Variables:
These configs send mail through CS's main AWS account.
```
# SMTP EMAIL CONFIG
heroku config:set SMTP_SERVER="email-smtp.us-east-1.amazonaws.com" -a occ-lynx-dev
heroku config:set SMTP_USER_NAME="YOURSMTPUSERNAME" -a occ-lynx-dev
heroku config:set SMTP_PASSWORD="YOURSMTPPASSWORD" -a occ-lynx-dev
heroku config:set SMTP_FROM_ADDRESS="no-reply@lynx.com" -a occ-lynx-dev
heroku config:set MAIL_HOST="http//occ-lynx-dev.herokuapp.com/" -a occ-lynx-dev
```

Set MAIL_HOST to the app's URL (e.g. http://occ-dev.herokuapp.com/), and the SMTP variables based on the info in the local_env.yml file in the LYNX folder of this repo.

## 8. Setup SMS (Optional)

In order to enable SMS, set the following parameter.

```
heroku config:set AWS_SMS_REGION='us-east-1' -a occ-lynx-dev
```

## 9. Setup Papertrail
Login to Heroku and find your heroku app. Add the Papertrail add on.  This is used to store logging and provide alerts when errors occur.

## 10. Setup Task Scheduler
In Heroku, go to Overview > Configure Addons, and enter "Heroku Scheduler" in the add-ons search bar. Provision it, and then click on the Heroku Scheduler in the list of add-ons. Click "add new job" and set up a job to run the follow every day:
```
rake scheduled:daily
```
This will cause any tasks selected in the daily_scheduled_tasks config to be run daily by the scheduler. 

## 11. Set Google API Key

Create a Google API Key for this client, and set the following parameter.

```
heroku config:set GOOGLE_API_KEY='YOUGOOGLEAPIKEY' -a occ-lynx-dev
```

## 12. (Optional) Add Monitoring

If you are building a production system, you should add tests to the [oneclick monitoring app](http://oneclick-monitor.herokuapp.com).

# Server Configuration

This section will walk you through configuration OCC via the OCC Admin Interface. 

## Login
Login to a new OCC instance with:

    username: admin@oneclick.com
    password: YOURADMINPASSWORD

## Configure OpenTripPlanner
Almost every trip type in OCC relies on OpenTripPlanner (OTP).  These instructions assume that you already have an OTP server running and merely provide information on connecting OCC with your OTP server.

[Click here for instructions on setting up an OTP Server](OpenTripPlanner-Setup)

To connect OCC with OTP, login as an administrator and open the Configurations page.

Set the location of the OpenTripPlanner server to

    http://otp-lynx.camsys-apps.com:8080/otp/routers/fl

## Uber

In order to connect the APP with Uber, you will need to create a new app at [developer.uber.com](https://developer.uber.com/)

Once you create an app at Uber's developer site, go to the OCC Configuration page and add the Server Token to the Uber Token Configuration.

## TaxiFareFinder

In order to use TaxiFareFinder, you will need to visit [TaxiFareFinder](https://www.taxifarefinder.com/contactus.php) and request a token.

Once you have a token, add it to the Configuration page.

## TODO Load Geographies
### Load Cities
### Load Counties

## Other Configs

Here is a list of other configs that are not controlled through the UI or mentioned above.

### Config.guest_user_email_domain

This is the email address that guest users have.  This should not be changed once a server is turned on.  By default this is "example.com"

### Home Page Dashboard Reports

You can configure the admin home page to display one or more informative dashboard reports. To do this, open up the rails console and set the dashboard_reports config:
```
Config.dashboard_reports = [ :planned_trips_this_week, :unique_users_this_week ]
```

Available Reports include:
```
:planned_trips_this_week
:unique_users_this_week
```


# Troubleshooting

##  My geographies are not working or are breaking migrations.

### 1. Confirm RGeo is Setup 

[Instructions found here](https://github.com/camsys/oneclick-devops/wiki/Oneclick-Core-New-Server-Setup#b-setup-rgeo)

### 2. Confirm that the correct database prefix is used

*THIS SHOULD BE DONE AUTOMATICALLY in database.yml*
However, if it isn't working for some reason and the database isn't recognizing geographic data types, you can troubleshoot by doing the following:

Change the prefix of the DATABASE_URL Heroku config variable from `postgres://` to `postgis://`

Based on these instructions: https://devcenter.heroku.com/articles/rails-database-connection-behavior

