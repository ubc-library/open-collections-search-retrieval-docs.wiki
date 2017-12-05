# OC search algorithms

OC uses two different search algorithms:

**Basic search** queries are processed using a custom weighted ElasticSearch query string designed to surface the most relevant content (based largely on which fields matching keywords are found). Note that for performance reasons not all fields are searched in basic search queries. The list of searchable field and the custom-weighted ElasticSearch query is described in detail below.

Basic search queries are any queries entered on the search box on Open Collections landing page (https://open.library.ubc.ca/) or search results page, except for:

* Queries containing capital keywords such as AND,OR,NOR etc. (boolean operators in capital letters).
* Queries using the “field:” construction. Example: campus:(UBCV)
* Queries surrounded by double quotation marks. Example: "Web Service"

The queries listed above are interpreted as Advanced/Boolean search queries and follow the algorithm described below. 

**Advanced/Boolean** search queries are processed as they are written using the Lucene Search Syntax rules (see https://open.library.ubc.ca/search/advanced for more info). Advanced search queries can be performed with the help of the query builder on the advanced search page, or in any other OC basic search box since using the correct syntax.

It is expected that the two different approaches will yield differently weighted results lists. This allows users to use a different approach when one strategy is not effective.

Questions or recommendations should be added to LDPS-1058 for review by the OC advisory group.


