# Search strategies

Following the search strategies below will increase your chances to retrieve the desired resource. You can use this tips in **any search bar in the Open Collections site** (except by the [query builder](https://github.com/ubc-library/open-collections-search-retrieval-docs/wiki/images/query_builder.png) on the advanced search page).

The following queries use the **advanced search** algorithm and will search for all metadata fields:

* Queries containing capital keywords such as `AND,OR,NOR` etc. (boolean operators in capital letters).
* Queries using the “field:” construction. Example: `campus:(UBCV)`
* Queries surrounded by double quotation marks. Example: `"Web Service"`

Any other queries use the **basic search** algorithm and will restrict the search to the following metadata fields:

* Affiliation (affiliation)
* Campus (campus)
* Category (category)
* Collection (collection)
* Contents (contents)
* Creator (creator)
* Date (date)
* Degree (degree)
* Description (description)
* Genre (genre)
* Geographic Location (geographicLocation)
* Language (language)
* Peer Review Status (peerReviewStatus)
* Person Or Corporation (personOrCorporation)
* Program (program)
* Scholarly Level (scholarlyLevel)
* Series (series)
* Subject (subject)
* Title (title)
* Type (type)

### **Creator** 
If you are looking for authors, editors, composers, directors, organizations, etc, searches for `creator:( firstname lastname )` or `creator:( lastname firstname )` will display results that match all terms in the creator field, by relevance. 
`E.g.: creator:( Charles Darwin )`

For more precise results, `creator:“Lastname, firstname”` will return results that match this exact string of words within the field creator. `E.g.: creator:”Darwin, Charles”`

Keep in mind middle name abbreviations and first name abbreviations in the case of academic papers.

### **Collection** 
The best way to access a collection is to use the _“Browse by Collection”_ feature. This ensures you have access to the collection landing page and to the complete list of resources.

[<img src="https://github.com/ubc-library/open-collections-search-retrieval-docs/wiki/images/search_bar.png" height="150">](https://github.com/ubc-library/open-collections-search-retrieval-docs/wiki/images/search_bar.png)

### **Date** 
If you are looking for an item that was created on a specific date, you can add `AND dateCreated:YYYY-MM-DD` to the end of your query. 
`E.g.: Charles Darwin AND dateCreated:1874-03-21`

It is also possible to filter your results based on a date range, using the date filter in the left sidebar on the search results page.

### **DOI or any other identifiers** 
DOIs and identifiers fields are only searchable by the advanced search algorithm, meaning that the queries must be surrounded by quotation marks:
`E.g.: "10.14288/1.0000087" `
`E.g.: "RBSC_ARC_1731_1_16"`

### **Title**
If you are unsure about the exact title, you can use `title:( Keyword1 Keyword2 )`.
`E.g.: title:( Research Library )`

Phrases wrapped in double quotation marks or between parenthesis will be matched exactly. 
`E.g.: title:"Sketches in British Columbia"`

### **UBC community and its partners materials**
If you are looking for research and teaching materials created by the UBC community and its partners, you can opt to search cIRcle records only (radius button under the search bar).

[<img src="https://github.com/ubc-library/open-collections-search-retrieval-docs/wiki/images/search_bar.png" height="150">](https://github.com/ubc-library/open-collections-search-retrieval-docs/wiki/images/search_bar.png)

### **Filters**
Filters will show up in the left sidebar on the search results page.

[<img src="https://github.com/ubc-library/open-collections-search-retrieval-docs/wiki/images/facets1.png" height="150">](https://github.com/ubc-library/open-collections-search-retrieval-docs/wiki/images/facets2.png)

Search results can be filtered by:

* Collection
* Creator
* Date
* Type
* Genre
* Campus
* Subject
* Affiliation
* Degree
* Program

# Advanced/Boolean search queries 

You can use this syntax in any search bar in the Open Collections site to quickly execute complex queries instead of using the advanced [query builder](https://github.com/ubc-library/open-collections-search-retrieval-docs/wiki/images/query_builder.png) tool on the advanced search page.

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

