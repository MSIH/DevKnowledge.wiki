https://github.com/firebase/geofire

GeoFire is set of open-source libraries for JavaScript, Objective-C, and Java that allow you to store and query a set of keys based on their geographic location. At its heart, GeoFire simply stores locations with string keys. Its main benefit, however, is the possibility of retrieving only those keys within a given geographic area. Geofire uses [GeoHash](https://en.wikipedia.org/wiki/Geohash).

* Search Google for GeoHash https://www.google.com/search?q=GeoHash
* GeoHash in Java https://github.com/kungfoo/geohash-java


The Firebase database does not allow you to query on more than one field. Which is a problem with location data, which is normally stored as longitude and latitude.

https://www.tutorialspoint.com/firebase/firebase_filtering_data.htm