# How to Set Up 1-Click Locally

## 1. Prerequisites

+ git
+ postgres
+ postgis
+ rbenv (ruby package manager)
+ ruby

Install all of your prequisites using [homebrew](http://brew.sh/)

```
brew install git postgres postgis
```

Install Ruby and rbenv

Install rbenv
```
brew install rbenv ruby-build
```

Add rbenv to bash so that it loads every time you open a terminal
```
echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.bash_profile
source ~/.bash_profile
```

Install Ruby
```
rbenv install 2.4.0
ruby -v

```
2. Clone It
CD into your projects folder

git clone <the project>

cd oneclick-core
rbenv local 2.4.0 #Tells this project to use ruby 2.4.0

3.
gem install bundler
bundle install

4. 
Ensure postgres is running before executing the following command.

Optional:
alias start-psql='pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start'
alias stop-psql='pg_ctl -D /usr/local/var/postgres stop -s -m fast'

```
rake db:setup
```

5. Rails s 
