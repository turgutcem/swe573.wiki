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
SPARQL is the standard query language for Linked Open Data on the web. In order to examine Wikidata , we'll use SPARQL natively, but at the stage of development and production , it might be more beneficial to use wrappers for the programming language of choice. 
It is possible to examine Wikidata from it's own query service(https://query.wikidata.org/) and also there is a greate web tutorial by wikimedia Israel(https://wdqs-tutorial.toolforge.org/).

Let's search for all movies in the Harry Potter series. First , let's look at the property of being part of a series in Wikidata.
P179 is that property. It's crucial to remember that properties start with P and items start with Q. Then, we should look for Harry Potter item, which is 
Q216930 . So our query should be formulated as:  
`    SELECT ?item  ?itemLabel ?itemDescription  `
    `WHERE  `
    `{  `
      `?item wdt:P179 wd:Q216930.  `
      `SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }  `
    `}  `

Every variable which we want to be returned in the query starts with a question mark(`?item`,`?itemLabel`,`?itemDescription`) and we get it with a `SELECT` statement , just like a normal SQL query. Label and Description are special words for the query executor, that is , if we had named variable as `?movie` , we would obtain Label and Description with  `?movieLabel` and `?movieDescription`. `wdt:` is a prefix for properties and `wd:` is a prefix for items. So the query says `?item has property of being in the series(P179) of Harry Potter(Q216930)`. `SERVICE wikibase:label` part of the query returns data in a more human readable format.  

The resulting set can be seen from the image below(this is html output of the result set which wikidata query executor gave, there are other possible options to extract the result set such as JSON,CSV,TSV etc.) : 

![image](https://user-images.githubusercontent.com/65088256/195091486-6e584d97-ec7a-43c7-ba4f-c1c97b3d884a.png)

For learning how to build more complex queries , the tutorials mentioned above and references mentioned below can be used. 

### 3- References

1. https://en.wikipedia.org/wiki/Linked_data
2. https://en.wikipedia.org/wiki/Open_data
3. https://www.wikidata.org/wiki/Wikidata:Introduction
4. https://www.wikidata.org/wiki/Wikidata:Identifiers
5. https://www.wikidata.org/wiki/Help:Data_type
6. A very nice explanation of what Wikidata is and how it is structured from the founder of the project: https://www.youtube.com/watch?v=Oips1aW738Q
7. Extremely helpul tutorial to understand SPARQL and use it efficiently: https://wdqs-tutorial.toolforge.org/
8. Examine wikidata from: https://query.wikidata.org/
9. Another nice tutriol for SPARQL: https://www.youtube.com/watch?v=kJph4q0Im98