Wikidata is a free and open knowledge base, containing information for both machines and humans in purpose of easier data management.

The information gathered are also available, as more readable content, in Wikipedia and other similar Wikis.

## Wikidata APIs

Wikidata offers a wide range of general data about our universe as well as links to other databases.It can be edited by anyone and is maintained by Wikidata's editor community.

To use a Wikidata query, one may simply change the example code below with correct ids, marked with "%";

`SELECT ?item ?itemLabel WHERE {
  ?item wdt:% wd:%. SERVICE wikibase:label { 
    bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". 
  } 
}`

=====

As being a database model, `SELECT WHERE` is used to find any kind of information within the knowledge base.