### 1- What is Wikidata ? 
Suppose we'd like to find out which cities have female mayors.Traditional solution to this problem is to query(or write it down) all the cities and their mayors,then check if which one is woman or not.This is where Wikidata enters in with a better way to respond such questions.Wikidata is an **open knowledge graph** that is powering Wikipedia and many other projects.It provides **structured linked data** with resolvable persistent identifiers.

### 2- How does Wikidata work ?
Wikidata is a central storage repository.It consists mainly of **items** and each item has a **label**,a **description** and **aliases**.**Statements** , which are at the heart of structuring data , describe characteristics of an item.Statement consists of a  **property** and a **value**.Data types define how the statement will behave and what kind of data they take, since not all values are items. For more information about the Wikidata data types, look at the reference section . 

* Items are identified by Q and a number , such as Q38545(this is item ID for Adana)
* Properties are identified by P and a number,such as P37(this is property ID for official language)

| Item | Property | Value |
| ------------- | ------------- | ------------- |
|Q38545|P37|Q256|
|Adana|Official Language|Turkish|

Wikidata is not about the truth! It presents what the external sources say about different items and filter them to decide for wikidata which sources actually are trustable.There are many external authority resource databases,investigating them is out of the scope of this research,but still, one can find out some **references** from a statement's reference section.

### 3- Querying Wikidata with SPARQL

It is possible to examine Wikidata from it's own query service(https://query.wikidata.org/) and also there is a greate web tutorial by wikimedia Israel(https://wdqs-tutorial.toolforge.org/).


https://en.wikipedia.org/wiki/Linked_data
https://en.wikipedia.org/wiki/Open_data
https://www.wikidata.org/wiki/Wikidata:Introduction
https://www.wikidata.org/wiki/Wikidata:Identifiers
https://www.wikidata.org/wiki/Help:Data_type
https://www.youtube.com/watch?v=Oips1aW738Q
https://wdqs-tutorial.toolforge.org/
https://query.wikidata.org/
https://www.wikidata.org/wiki/Help:Data_type