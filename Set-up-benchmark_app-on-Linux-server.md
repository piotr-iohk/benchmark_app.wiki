This guide describes how to set up benchmark up on Linux server from scratch.

## Install ruby
 - Install `rbenv`: https://github.com/rbenv/rbenv#basic-git-checkout
 - Install ruby 2.7.1: `rbenv install 2.7.1`

## Install Postgres

```
sudo apt update
sudo apt install postgresql postgresql-contrib libpq-dev
sudo systemctl start postgresql.service
```

## Set up database
- Create user
```
$ sudo -i -u postgres
postgres@ip-xxx-xx-xx-xxx:~$ createuser --interactive
Enter name of role to add: benchmark
Shall the new role be a superuser? (y/n) y
postgres@ip-xxx-xx-xx-xxx:~$ exit

$ sudo adduser benchmark
```
- Create database
> :information_source: User `benchmark` will automatically connect to the database named `benchmark`.
```
sudo -u postgres createdb benchmark
```

## Set up env variables
You can put this in your `~/.bashrc`.

```
export BUILDKITE_API_TOKEN=<get it from buildkite>
export APP_ENV=production
export BENCH_DB_PATH=postgres://benchmark:yourverysecurepassword@localhost/benchmark
```

## Checkout and start the app
- Checkout and configure dependecies
```
mkdir apps
cd apps
git clone https://github.com/piotr-iohk/benchmark_app.git
rbenv local 2.7.1
bundle install
```
- Migrate db
```
rake db:migrate
```
