Wikidata is a free and open knowledge base, containing information for both machines and humans in purpose of easier data management.

The information gathered are also available, as more readable content, in Wikipedia and other similar Wikis.

## Wikidata APIs

Wikidata offers a wide range of general data about our universe as well as links to other databases.It can be edited by anyone and is maintained by Wikidata's editor community.

To use a Wikidata query for Pokemons, one may simply copy/paste the example code below.

`SELECT DISTINCT ?pokemon ?pokemonLabel ?pokedexNumber
WHERE
{
    ?pokemon wdt:P31/wdt:P279* wd:Q3966183 .
    ?pokemon p:P1685 ?statement.
    ?statement ps:P1685 ?pokedexNumber;
              pq:P972 wd:Q20005020.
    FILTER (! wikibase:isSomeValue(?pokedexNumber) )
    SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en" }
}
ORDER BY (?pokedexNumber)`

=====

As being a database model, `SELECT WHERE` is used to find any kind of information within the knowledge base.

The "?" marked variables ?pokemon, ?pokemonLabel and ?pokedexNumber, means that we want to see the results with these format.

The example code inside the `WHERE` logic, includes some unique ids, which is used inside WikiData queries to find the results in the knowledge base.

The end code `ORDER BY (?pokedexNumber)` , orders the results regarding the pokedex number of the pokemons.


