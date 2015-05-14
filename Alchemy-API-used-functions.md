## About
This page presents the functions used in the Licenta project from the AlchemyAPI framework.

## Entity Extraction Function

The [**Entity Extraction Function**](http://www.alchemyapi.com/api/entity/proc.html) supports three HTTP methods:
* **URLGetRankedNamedEntities** - extracts the Entities from a given available web page
* **HTMLGetRankedNamedEntities** - extracts the Entities from a given local html document
* **TextGetRankedNamedEntities** - extracts the Entities from a given local text document

In the project I have used the **URLGetRankedNamedEntities**, because I will supply the application with the the user's navigation history url links. The call of this function returns a response in one of the four available formats: **XML** (the default one), **JSON**, **RDF** and **Microformats**.

I will present only a part of the fields returned in the response of the **URLGetRankedNamedEntities** method. All of these fields relate to a single detected Entity. The full list of fields is presented near the end of [this](http://www.alchemyapi.com/api/entity/urls.html#rurl) page:

* **status** - Signals if the call of the method encountered an error or not
* **language** - Represents the identified spoken language of the given url page
* **url** - The requested url, given as parameter to the method
* **type** - The Entity type, e.g. Company, Person, Organization etc.
* **relevance** - How well does the Entity fits in the context present on the url page. How much does it relates to what it is been discussed on the url page
* **count** - The number of occurrences of the identified Entity
* **text** - The Entity name, e.g. "Santa Rosa County"
* **disambiguated** - Gives additional information when a confusion might occur, for example a situation in which we need to reason whether we refer to Michael Jackson the singer or just to a person which has the same name. The additional information contains references to knowledge bases such as dbpedia, yago, freebase etc.

If specified as parameter,the Entity's sentiment value can be retrieved with the method's call, but the call will be counted as a double transaction.