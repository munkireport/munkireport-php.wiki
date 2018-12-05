# Getting Started

A reporting system for [munki](https://github.com/munki/munki/).

* [Getting Started](#getting-started)
    * [Features](#features)
    * [Searching the wiki](#searching-the-wiki)
    * [Details](#details)
    * [Setup](#setup)
    * [Requirements](#requirements)
        * [Server side](#server-side)
        * [Client side](#client-side)
        * [Upgrading](#upgrading)
    * [Customization](#customization)
    * [Extend Munkireport](#extend-munkireport)
    * [Screenshots](#screenshots)

## Features

* Quick overview of your Mac fleet with a dashboard
* Get reports on many features (hardware types, disk usage, etc)
* Lightweight: only sends reports when facts have changed
* Modular: add your own reporting items without hacking the core
* Datatables serverside processing: short loading times for tables, no large memory allocations on the client
* Looks great on high resolution displays
* Responsive web design (adapts to screen size)

## Searching the wiki

To search this wiki use the "Search" field in the GitHub navigation bar above. Then on the search results page select the "Wiki" option or [click here](https://github.com/munkireport/munkireport-php/search?q=&type=Wikis&utf8=%E2%9C%93).

## Details

See the [Quick Demo](Quick-Demo) for a walk-through of setting up a functional MunkiReport server. This is a quick and easy way to get started with MunkiReport, and is a recommended starting point for people new to MunkiReport.

## Setup

* [[Server setup]]
* [[Client setup]]

## Requirements

Apart from munki clients doing reporting, MunkiReport relies on:

### Server side

* A webserver (runs fine with Apache, IIS and nginx)
* php version 5.6 or higher with pdo-sqlite3 or pdo-mysql and libxml
* Starting with MunkiReport version 3, PHP > version 7.0.27 is required.
* If using MySQL, version 5.7 or higher is recommended.

### Client side

A Client running munki and Mac OS X 10.6 and up

### Upgrading

If you're coming from an older version of MunkiReport, here's some instructions on how to do a safe upgrade: 

* [[General Upgrade Procedures]]
* [[How to Upgrade Versions]]

## Customization

* [[Customize the interface]]

## Extend Munkireport

One of the goals of this version of MunkiReport is to make it easier to extend the base install with your own data/widgets. Although there is still a lot of work to be done to make MunkiReport truly customizable, some things are in place to modify things.

* [[How-to-create-a-widget]]
* [[How-to-create-a-module]]


## Screenshots

**Dashboard view**

![Dashboard view](https://github.com/munkireport/munkireport-php/wiki/assets/pics/dashboard.png)

**Reports view**

![Reports view](https://github.com/munkireport/munkireport-php/wiki/assets/pics/reports.png)

**Munki list view**

![Reports view](https://github.com/munkireport/munkireport-php/wiki/assets/pics/munki_list.png)

**Warranty list view**

![Reports view](https://github.com/munkireport/munkireport-php/wiki/assets/pics/warranty_list.png)