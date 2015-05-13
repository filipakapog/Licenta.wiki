## About
This page presents the function used in the Licenta project from the AlchemyAPI framework.

## Entity Extraction Function

The [entity extraction function](http://www.alchemyapi.com/api/entity/proc.html) supports three HTTP methods:
* **URLGetRankedNamedEntities** - extracts the Entities from a given available web page
* **HTMLGetRankedNamedEntities** - extracts the Entities from a given local html document
* **TextGetRankedNamedEntities** - extracts the Entities from a given local text document

In the project I have used the **URLGetRankedNamedEntities**, because I will supply the application with the history links of the user's navigation. The call of this function returns a response in one of the four available formats: **XML** (the default one), **JSON**, **RDF** and **Microformats**.

The return of the **URLGetRankedNamedEntities** method returns a [response]() with the following information:

* 