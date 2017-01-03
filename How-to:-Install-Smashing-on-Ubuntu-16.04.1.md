# How to: Install Smashing on Ubuntu 16.04.1

This guide will take you through the steps required in order to get smashing running on a **fresh new-build of [Ubuntu 16.04.1 LTS](https://www.ubuntu.com/download/server)**.

***

_Please Note:_

_1. I have added additional gems to this guide as they add functionality to the widgets on my smashing dashboard, so feel free to leave those out if you want._

_2. Replace all UPPER CASE text with your details._

_3. My VM specs: 2GB RAM, 2vCPU, 25GB HDD & 1 NIC adapter._

***

### Let's go ahead and get some pre-reqs done and get Ruby installed...

`sudo apt-get update && sudo apt-get -y upgrade`

`sudo apt-get -y install git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev nodejs unzip make libmysqlclient-dev`

`cd ~ && wget http://ftp.ruby-lang.org/pub/ruby/2.2/ruby-2.2.6.tar.gz`

`tar -xzvf ruby-2.2.6.tar.gz`

`cd ruby-2.2.6/`

`./configure`

`make`

`sudo make install`

`ruby -v`

_At the time of writing, the version is "ruby 2.2.6p396 (2016-11-15 revision 56800)._



### ... configure git ...

`git config --global user.name "YOUR GITHUB USERNAME"`

`git config --global user.email "YOUR GITHUB EMAIL"`

If you want to expand upon the git config with some security _(never a bad idea!)_, then feel to run through [this guide](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/). 



### ... next up, let's go grab some gems ...

`sudo gem install bundler roo mysql2 bundle htmlentities rdf-rdfxml xml-simple simple-rss httparty json google-api-client puma passenger`

`sudo gem install smashing`

_Be patient with both the sinatra & sinatra-contrib gems, as they do take some time to complete!_



### ... finally, lets get Smashing! :) 

`mkdir -p ~/github && cd ~/github`

_At this point I went ahead and forked `smashing/smashing` into my own profile. Then I cloned my fork onto my Ubuntu VM..._

`git clone https://github.com/YOUR_ACCOUNT_NAME/smashing`

`cd smashing/`

`smashing new MY_PROJECT`

`cd MY_PROJECT`

Go ahead and edit the `Gemfile` in your new project's folder and once you are done, run a `bundle install` command, followed by `smashing start`. You should be now be able to view your dashboard at `http://your.ubuntu.server.ip:3030`


***

Hope this guide helps some of you out & if you have any questions/comments, then please create a ticket in the issues section.

Martyn T. Keigher.