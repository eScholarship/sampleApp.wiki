For Non-Hierarchical Faceting:

- Filters refer to selected query parameters, facets refer to a given field's values within the constraints of any other search parameters. Ex: 

```
Field: Content Type
Facets: [Image, Text, Audio, Video]
Filters: [Image]
```

- Facet sets do not change as order, rows, or start parameters change on a results set
- Filters selected for a single field are ORed; filters selected for different fields are ANDed
- Each field requires a maximum of 1 query to obtain that field's facets and counts: the query with a full set of parameters *except* for any filters specified for the given field. Justification:
    - Filters of the same field are ORed together, thus any filter selection for a given field must not be taken into account when generating that field's facet set. 
    - Filters of different fields are ANDed together, thus any filter selection for all other fields must be taken into account when generating a given field's facet set. 
- If a field has no selected filters, that field can get its facet list from the query with a full set of parameters
- If a filter is added one at a time, all facets but those of the newly selected filter's field must be updated. When we run the query to generate that field's facets, we will disregard all filter selection for that field anyway. 
