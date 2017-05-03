This guide will take you through the steps required in order to get smashing running on a fresh installation of Ubuntu. This was tested using Ubuntu Server 14.04 LTS and Ubuntu 16.04 LTS but should also work for other recent Ubuntu versions including desktop versions. Replace all UPPER_CASE text with your details.

### Installing Smashing 

#### Ruby & NodeJS

```sh
sudo apt-get update
sudo apt-get install ruby ruby-dev build-essential nodejs
```

NodeJS is one of the possible Javascript engines required by [execjs](https://github.com/sstephenson/execjs). You may try using one of the other choices too (untested).

#### Required gems

```sh
sudo gem install smashing bundler
```

#### Optional gems (adding functionality to Smashing widgets)

```sh
sudo gem install roo mysql2 htmlentities rdf-rdfxml xml-simple simple-rss tiny_tds httparty json nokogiri google-api-client puma passenger
```

### Create Smashing project

```sh
mkdir ~/smashing-dashboards && cd ~/smashing-dashboards
smashing new MY_PROJECT
cd my_project
```

Go ahead and edit the `Gemfile` in your new project's folder and run

```sh
bundle install
```

**Ubuntu 14.04 note**: when you run into the error

> Gem::InstallError: public_suffix requires Ruby version >= 2.0.
> An error occurred while installing public_suffix (2.0.5), and Bundler cannot continue.
> Make sure that gem install public_suffix -v '2.0.5' succeeds before bundling.

try running `bundle install` again. [public_suffix](https://rubygems.org/gems/public_suffix) is a dependency of [addressable 2.5+](https://rubygems.org/gems/addressable) but we only need addressable 2.3. Thus addressable 2.4.0 will be installed and the error goes away.

### Start dashboard

Run `smashing start` and you should be now be able to view your dashboard at `http://YOUR.SERVER.DNS.NAME:3030`