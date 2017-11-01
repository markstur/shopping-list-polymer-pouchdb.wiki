# Short Name

Create an Offline First Shopping List with Polymer and PouchDB

# Short Description

Create an Offline First Progressive Web App to provide the convenience of a web app with the performance of a native app. Using an Offline First design, this Shopping List app lets you manage your lists offline and will sync them when you are online.

# Offering Type

Cognitive & Data Analytics

# Introduction

Shopping List is an Offline First demo Progressive Web App built using Polymer and PouchDB. The app is designed to work offline and will sync with Cloudant NoSQLDB when online.

# Author

By Bradley Holt and Mark Sturdevant

# Code

* https://github.com/ibm-watson-data-lab/shopping-list-polymer-pouchdb

# Demo

* https://ibm-watson-data-lab.github.io/shopping-list-polymer-pouchdb/

# Video

* TODO

# Overview

We created a series of Offline First demo apps, each built using a different stack. This one uses Polymer to create a Progressive Web App. By using a Service Worker and PouchDB, shopping list data is cached locally to allow the app to work while offline. When online, PouchDB syncs with Cloudant NoSQL DB or CouchDB to allow the shopping lists to be shared across devices.

When the reader has completed this journey, they will understand how to:

* Implement an app database that runs in the browser with local data when offline, and syncs with a remote database when online.
* Create an Offline First Progressive Web App.

# Flow

![](https://github.com/markstur/shopping-list-polymer-pouchdb/blob/cfbuild/doc/source/images/architecture.png)

1. The user manages shopping lists using the Offline First web app.
2. Polymer is used to make it a Progressive Web App with Web Components and Service Workers.
3. The shopping lists are stored locally in PouchDB while offline.
4. When online, PouchDB syncs with Cloudant.

# Included components
* [Cloudant NoSQL DB](https://console.ng.bluemix.net/catalog/services/cloudant-nosql-db): A fully managed data layer designed for modern web and mobile applications that leverages a flexible JSON schema.

# Featured technologies
* [Offline First](https://www.ibm.com/analytics/us/en/technology/offline-first/): In a data-first world, your web and native apps need to deliver excellent user experiences, including during network disruptions. The Offline First approach to application development puts performance first and recognizes that network downtime is a fact of life.
* [Progressive Web Apps](https://developers.google.com/web/progressive-web-apps/): A Progressive Web App provides both the discoverability of a web app and the reliable, fast, and engaging user experience of a native mobile app. 
* [Polymer](https://www.polymer-project.org/): Libraries, tools, and patterns for building Progressive Web Apps using web platform features such as Web Components, Service Workers, and HTTP/2.
* [PouchDB](https://pouchdb.com/): An open source JavaScript database that syncs with anything that implements the CouchDB Replication Protocol.
* [Databases](https://en.wikipedia.org/wiki/IBM_Information_Management_System#.22Full_Function.22_databases): Repository for storing and managing collections of data.

# Blog

TODO

# Links

* [ibm-watson-data-lab/shopping-list](https://github.com/ibm-watson-data-lab/shopping-list): A series of Offline First shopping list demo apps, each built using a different stack
* [PWA Stats](https://www.pwastats.com/): A community-driven list of stats and news related to Progressive Web Apps
* [Web Components](https://www.webcomponents.org/): Open standard for components and widgets that are customizable, reusable, and encapsulated
* [Polymer App Toolbox](https://www.polymer-project.org/2.0/toolbox/): Components, tools, and templates for building Progressive Web Apps with Polymer and Web Components
* [Polymer App Toolbox - Starter Kit](https://github.com/PolymerElements/polymer-starter-kit): A starter kit for building Polymer apps
