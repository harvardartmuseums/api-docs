# Medium

Contains information on the mediums (the materials that are applied in the making of an object) used to describe items in the Harvard Art Museums collections. This information is oftentimes provided by the Harvard Art Museums' conservators as a result of their expertise, technical examination, and/or analysis.

## Get Mediums

`GET /medium` will get all mediums.

Include one or more of the following parameters to filter the items.

| Parameter | Value |
| :--------- | :----- |
| apikey | YOUR API KEY ***required*** |
| q | FIELD:VALUE (see [Elasticsearch Query String syntax](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-query-string-query) for more options) |
| size | 0-9+ |
| page | 0-9+ |
| sort | FIELD NAME or "random" or "random:[SEED NUMBER]" |
| sortorder | asc or desc |
| fields | comma separated list of data fields you want in the output |
| aggregation |  see [Elasticsearch aggregations](https://www.elastic.co/docs/explore-analyze/query-filter/aggregations) |
| id | pipe separated list of record IDs |
| usedby | `group:GROUP ID`, i.e. the literal word `group` followed by a numeric [group](group.md) ID, as in `usedby=group:2040129`. `group` is the only supported prefix; any other prefix, a bare `group`, or a non-numeric ID returns a 400 |
| level | [0-9+]; a non-numeric value returns a 400 rather than being ignored |
| parent | [0-9+]; a non-numeric value returns a 400 rather than being ignored |

#### Examples

> https://api.harvardartmuseums.org/medium  
> Returns all of the mediums.

#### Response

```json
{
    "info": {
        "totalrecordsperquery": 3,
        "totalrecords": 271,
        "pages": 91,
        "page": 1,
        "next": "https://api.harvardartmuseums.org/medium?size=3&page=2",
        "responsetime": "6 ms"
    },
    "records": [
        {
            "objectcount": null,
            "id": 2039518,
            "lastupdate": "2015-11-22T03:18:09-0500",
            "haschildren": 0,
            "level": 1,
            "pathforward": "",
            "name": "Resin",
            "parentmediumid": null,
            "mediumid": 2039518
        },
        {
            "objectcount": null,
            "id": 2036627,
            "lastupdate": "2015-11-22T03:18:09-0500",
            "haschildren": 0,
            "level": 1,
            "pathforward": "",
            "name": "Varnish",
            "parentmediumid": null,
            "mediumid": 2036627
        },
        {
            "objectcount": 14,
            "id": 2035845,
            "lastupdate": "2015-11-22T03:18:09-0500",
            "haschildren": 0,
            "level": 1,
            "pathforward": "",
            "name": "Hair",
            "parentmediumid": null,
            "mediumid": 2035845
        }
    ]
}
```

## Get Medium

`GET /medium/MEDIUM_ID` will get the full record of the specified medium.

**pathforward** is the hierarchy above this medium, from the broadest level down, backslash separated and ending in a backslash — `"Metal\\leaf (metal)\\"` on *silver leaf*. It is empty for a medium at the top of the hierarchy. The same value appears as `path` on a facet, where it tells you which of several same-named values you are looking at — see [searching](search.md)

#### Examples

> https://api.harvardartmuseums.org/medium/2028206   
> Returns the full record for the medium Watercolor.  

#### Response

```json
{
    "mediumid": 2028206,
    "name": "Watercolor",
    "pathforward": "",
    "parentmediumid": null,
    "haschildren": 0,
    "level": 1,
    "objectcount": 2509,
    "id": 2028206,
    "lastupdate": "2015-11-22T03:18:09-0500"
}
```
