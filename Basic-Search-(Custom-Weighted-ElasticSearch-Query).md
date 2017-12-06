The code with the query string is available at
https://github.com/ubc-library/open-collections-search-retrieval-docs/blob/master/query-production.json.

Here is how to decipher the logic blocks:
```
x = number of search terms

if:
   x = 1 or x = 2, match both
else if:
   x > 2 and x < 7 match minimum 30%
else:
   x >= 7, match at least x - 3
```

**Examples:**
```
{
match: {
    "title": { /* the logic below applies to: Title */
        "query": searchParams.query, 
        "operator": "and", /* boost by 10 if search is all terms of title */
        "boost": 10
        }
    }
},
{
match: {
    "title": { /* the logic below applies to: Title */
        "query": searchParams.query, 
        "minimum_should_match": "2<-30% 9<-3", /* if 2 terms match both, else ~30% for up to 8, else if num terms x >= 9 match at least x-3 */
        "boost": 10
        }
    }
}
```

A diagram depicting the query string algorithm is available at
https://github.com/ubc-library/open-collections-search-retrieval-docs/blob/master/OC_Search_workflow.pdf. 

For non-nested items, if the matched terms are **not within** the fields listed below (meaning they are in the fields _genre, geographicLocation, language, type, category, peerReviewStatus, personOrCorporation, scholarlyLevel, series, campus, program, affiliation or degree_), the system will set the lenient parameter to true to ignore exceptions caused by data-type mismatches (such as trying to query a numeric field with a text query string), and follow the **standard procedure**:

* For searches consisting of two search terms, the system will display results that match all terms.
* For searches consisting of three to six search terms, the system will display results that match at least 30% of the terms.
* For searches consisting of more than seven search terms, the system will display results that match at least the total number of terms minus three.

### Creator
For non-nested items, if the matched terms are within field creator, the system will follow the standard procedure described above with the lenient parameter set to true. It will also follow a parallel procedure with the lenient parameter set to false, in which it will match a minimum of two terms and boost results by 2.0.

For nested items (ubc.internal.child.records), it will set the lenient parameter to false, match as least one of the terms and boost results by 2.0.

### Publisher
For non-nested items, if the matched terms are within field publisher, the system will follow the procedure with the lenient parameter set to false, match a minimum of two terms and boost results by 2.0.

### Subject
For non-nested items, if the matched terms are within field subject, the system will boost results by 1.5 and follow the standard procedure described above.

### Description or Contents
For non-nested items, if the matched terms are within fields description or contents, the system will boost results by 2.0 and follow the standard procedure described above.

For nested items (ubc.internal.child.records), if the matched terms are within field description, it will set the lenient parameter to false and match as least one of the terms.

### Transcript
For non-nested items, if the matched terms are within field transcript, the system will boost results by 2.0 and follow the standard procedure described above. It will also follow a parallel procedure with the lenient parameter set to false, in which it will try to match all terms and boost results by 2.0.

For nested items (ubc.internal.child.records), it will set the lenient parameter to false, match as least one of the terms and boost results by 3.5.

### Title
For non-nested items, if the matched terms are within field title, the system will boost results by 8.0 and follow the standard procedure described above. It will also follow a parallel procedure with the lenient parameter set to false, in which it will:
* Try to match all terms and boost results by 10.0.
* For searches consisting of two search terms, the system will match all terms and boost results by 6.0.
* For searches consisting of three to eight search terms, the system will match at least 30% of the terms and boost results by 6.0.
* For searches consisting of more than nine search terms, the system will match at least the total number of terms minus three and boost results by 6.0.

For nested items (ubc.internal.child.records), the system will set the lenient parameter to false, try to match at least one of the terms and boost results by 1.5.

### Alternate Title or Country
For non-nested items, if the matched terms are within field alternate title or country, the system will follow a procedure with the lenient parameter set to false, in which it will:
* Try to match all terms and boost results by 10.0.
* For searches consisting of two search terms, the system will match all terms and boost results by 6.0.
* For searches consisting of three to eight search terms, the system will match at least 30% of the terms and boost results by 6.0.
* For searches consisting of more than nine search terms, the system will match at least the total number of terms minus three and boost results by 6.0.

### Collection
For non-nested items, if the matched terms are within field transcript, the system will follow the standard procedure described above. It will also follow a parallel procedure with the lenient parameter set to false, in which it will:
* Try to match all terms and boost results by 10.0.
* For searches consisting of two search terms, the system will match all terms and boost results by 7.0.
* For searches consisting of three to six search terms, the system will match at least 30% of the terms and boost results by 7.0.
* For searches consisting of more than seven search terms, the system will match at least the total number of terms minus three and boost results by 7.0.

For nested items (ubc.internal.child.records), it will set the lenient parameter to false, match as least one of the terms and boost results by 2.0.

### Date
For non-nested items, if the matched terms are within field date, the system will simply display matching results.

