This guide will take you through the steps required in order to get smashing running on a **fresh installation of [Ubuntu 16.04 LTS](https://www.ubuntu.com/download/server)**.

***

_Please Note:_

_1. I have added additional gems to this guide as they add functionality to the widgets on my smashing dashboard, so feel free to leave those out if you want._

_2. Replace all UPPER CASE text with your details._

_3. My VM specs: 2GB RAM, 2vCPU, 25GB HDD & 1 NIC adapter._

***

### Installing Smashing 

#### Ruby & NodeJS

`sudo apt-get update && sudo apt-get install ruby ruby-dev build-essential nodejs`

NodeJS is one of the possible Javascript engines required by [execjs](https://github.com/sstephenson/execjs). You may try using one of the other choices too (untested).

#### Gems

`sudo gem install smashing bundler`

Optional gems adding functionality to Smashing widgets

`sudo gem install roo mysql2 htmlentities rdf-rdfxml xml-simple simple-rss tiny_tds httparty json nokogiri google-api-client puma passenger`

### Create Smashing project

`mkdir ~/smashing-dashboards && cd ~/smashing-dashboards`

`smashing new MY_PROJECT`

`cd MY_PROJECT`

Go ahead and edit the `Gemfile` in your new project's folder and once you are done, run a `bundle install` command.

### Start dashboard

Run `smashing start` and you should be now be able to view your dashboard at `http://YOUR.SERVER.DNS.NAME:3030`


***

Hope this guide helps some of you out & if you have any questions/comments, then please create a ticket in the issues section.

Martyn T. Keigher.