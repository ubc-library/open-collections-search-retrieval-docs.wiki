# Basic search queries

Coming soon.

# Advanced/Boolean search queries 

You can use this syntax in any search bar in the Open Collections site (except by the search bar on the advanced search page) to quickly execute complex queries without relying on the advanced query builder tool.

## Boolean operators

Boolean operators AND, NOT, and OR (all caps) between search terms to dictate how the terms are matched.

**Query examples:**
```
Historical AND Newspapers
#Will return records with both words.

title: ("North Pole" AND accurate)
#Will return records with both the expression “North Pole” and the word “accurate”, within the “title” field.

description: (map OR "engraved print" NOT 'south')
#Will return records with the word “map” or the expression “engraved print”, but not 'south' in the “description” field.
```
## Searching within a specific metadata field

Limit your query to a specific metadata field by prefixing it with the field name followed by a colon character. The prefixes in the field names you see here represent the defined vocabulary to which the field belongs. List of fields is available here: 
https://open.library.ubc.ca/docs#reference-fields

Searches within a field can also be done by using the query builder on the advanced search page. Note that not all fields are on the query builder menu for improved user experience. However, if they are searchable in OC (see [Search indexing and display of fields in OC](https://github.com/ubc-library/open-collections-search-retrieval-docs/wiki/Search-indexing-and-display-of-fields-in-OC) section), they can still be searched by building the query manually, following the syntax described above. 

**Query examples:**
```
title: "North Pole"
title: (North AND Pole)
#Both will return records with the expression “North Pole” within the “title” field.

title: "British Columbia" AND genre: maps
#Will return records with British Columbia within the “title”field and of genre maps.

geographic location: (*)
#Will return records that contain any information in the geographicLocation field.
```
## Searching exact phrase or expression

Phrases wrapped in double quotation marks or between parenthesis will be matched exactly.

**Query examples:**
```
"North Pole"
(North Pole)
#Will return records with the exact expression “North Pole”.
```
## Grouping queries

You may group queries using parentheses.

**Query examples:**
```
(title: "North Pole" AND accurate) AND (description: map OR "engraved print" NOT 'south') 
#This will search for items with 'North Pole' and 'accurate' in the title and either 'map' or 'engraved print', but not 'south' in the “description” field.
```
## Wildcard Searches

Lucene supports single and multiple character wildcard searches within single terms (not within phrase queries).

To perform a single character wildcard search use the "?" symbol. The single character wildcard search looks for terms that match that with the single character replaced.

To perform a multiple character wildcard search use the "*" symbol. Multiple character wildcard searches looks for 0 or more characters. 

Wildcard searches in the middle or the end of a term are possible, but you cannot use a * or ? symbol as the first character of a search.

**Query examples:**
```
Te?t
#Will search for "text" or "test" or “tent”, or any terms that match that with the single character replaced.

test*
#Will search, for example, for test, tests or tester.

sa*age
#Will search, for example, for “savage”, “salvage” and “sabotage”.

geographicLocation: (*)
#Will return records that contain any information in the geographicLocation field.
```

You can learn more advanced search techniques from the [Apache Lucene Query Syntax manual](http://lucene.apache.org/core/2_9_4/queryparsersyntax.html).

