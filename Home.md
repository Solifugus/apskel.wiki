# Overview

Apskel is short for Application Skeleton.  The Apskel framework helps develop and maintain over time, relatively small to very large and complex web applications.  The impetus for developing this framework was simply a way of doing things better (in my mind) than the frameworks I was used to working with.  Much of that "betterness" focused on the convergence of simplicity and versatility on web applications with many versions, environments, and over a long periods of time and change.

## Highlights
* Menu-driven structural design (command line tool)
* Operate under Apache web server and/or a Linux shell.
* Automatic identification of environment by URL substring and using proper database accordingly
* Automatic building of RESTful interfaces (POST/GET) with documentation and parameter cleansing
* View templates, recursively embeddable with auto-populating data fields
* Module subsystem for extensibility and sharing of capabilities 
* MVC (Model View Controller) design pattern (works with MySQL by default)
* Very clean and robust, overall

## Weaknesses 
* Not well optimized for Single Page applications
* 