For the scrapper, there are 2 different parts

* Scrapper of cities and stations: almost no changes over time. We parse cities and stations weekly with a scrapy project and store the cities in Mongolab, to server a JSON from there
* Scrapper of routes: real time scrapper. Storing a route doesn't make sense. There are thousands, and change every day

Anyway. we serve everything from a REST API built using Django. Our Django views can talk with:
* Mongolab, for cities and nucleos. [Example](http://cercanias-api.herokuapp.com/city/)
* Scrapy, for routes.

For the direct Scrapy talk, we have two different approaches:
* Start from Scrapy, and store the data in Django models
* Start from Django, and call Scrapy spiders from Django views

We choose the second one, because Django is the provider of our API, and we want a homogeneous service to offer: calls to our Django-based API