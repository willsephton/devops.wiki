[Home](https://github.com/willsephton/devops/wiki) - Prometheus and MySQLExporter functionality created and implemented by Will Sephton

Authors:
* Will Sephton
* Iona Pitt

# What is Prometheus?
Prometheus is used for monitoring and alerting, and is an open-source application. It is most often used as a multi-dimensional data model with time series data, and for graphing and dashboarding.

We have used Prometheus in our application for database tracking.

# User Guide

## The Dashboard

The Prometheus dashboard can be accessed on the 9090 port.

![Prometheus Dashboard](https://github.com/willsephton/devops/assets/91948192/f3b657d7-1848-42a3-a146-67b74e700ab0)

Inside the bar above the graph, an expression can be written based on the plugins used to scrape the data or depending on how the person running the diagnosis tool wants to see the data.

The MySQLExporter container is used on port 9104. This converts the database data into data that Prometheus can interpret into graphs. For example the graph shown below represents how many times and when the MySQLExporter scrapes data from the database.

![MySQLExporter Scraper Total Graph](https://github.com/willsephton/devops/assets/91948192/f2c9aea7-0a09-4f16-943a-30c80b9a4505)




# Updates to Page

2. Will Sephton filled in the Uses of Prometheus in the Web Application on the 04/12/2023
1. Iona Pitt created the page and added definition for Prometheus on the 03/12/2023