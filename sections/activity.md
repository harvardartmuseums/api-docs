# Activity

Contains information on activities specific to objects in the Harvard Art Museums collections.

## Get Activities

`GET /activity` will get all activities.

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
| object | OBJECT ID or pipe separated list of OBJECT IDs; a non-numeric value returns a 400 rather than being ignored |
| type | "edits", "pageviews", "uniquepageviews", "moves", "conservation", "studycenterviews", or "any" |

Several types of activities are available via this endpoint. They are described in the `activitytype` field. 

**Edits** refers to the number of times the descriptive data for an object has changed on a given day. This gives you no indication of what specifically has changed. 

**Pageviews** refers to the number of times an object was visited on the [museum's public website](http://www.harvardartmuseums.org) on a given day.

**Unique Pageviews** refers to the number of unique times an object was visited on the [museum's public website](http://www.harvardartmuseums.org) on a given day. This number is equal to or lower than pageviews.

**Conservation** refers to the number of times an object had a conservation report written about on a given day.

**Moves** refers to the number of times an object was physically moved on a given day. A move could be from one storage to location to another storage location. It could be storage to a gallery and so on.

**Study Center Views** refers to the number of times an object was viewed in the [Art Study Center](http://www.harvardartmuseums.org/teaching-and-research/art-study-center) on a given day.

#### Examples

> https://api.harvardartmuseums.org/activity?object=6772  
> Returns all of the activity for the [Marianne Brandt’s "Untitled [with Anna May Wong]"](www.harvardartmuseums.org/collections/object/6772).  

#### Response

```json
{
    "info": {
        "totalrecordsperquery": 5,
        "totalrecords": 3716,
        "pages": 744,
        "page": 1,
        "next": "https://api.harvardartmuseums.org/activity?object=6772&size=5&page=2",
        "responsetime": "18 ms"
    },
    "records": [
        {
            "id": "20130314000677203",
            "activityid": "20130314000677203",
            "objectid": 6772,
            "date": "2013-03-14",
            "changedate": "2013-03-25T12:02:25-04:00",
            "activitytype": "uniquepageviews",
            "activitycount": 1,
            "accesslevel": 1,
            "lastupdate": null
        },
        {
            "id": "20100429000677203",
            "activityid": "20100429000677203",
            "objectid": 6772,
            "date": "2010-04-29",
            "changedate": "2013-03-06T14:48:57-05:00",
            "activitytype": "uniquepageviews",
            "activitycount": 1,
            "accesslevel": 1,
            "lastupdate": null
        },
        {
            "id": "20121204000677203",
            "activityid": "20121204000677203",
            "objectid": 6772,
            "date": "2012-12-04",
            "changedate": "2013-03-06T14:48:57-05:00",
            "activitytype": "uniquepageviews",
            "activitycount": 1,
            "accesslevel": 1,
            "lastupdate": null
        },
        {
            "id": "20090531000677202",
            "activityid": "20090531000677202",
            "objectid": 6772,
            "date": "2009-05-31",
            "changedate": "2013-03-06T14:48:57-05:00",
            "activitytype": "pageviews",
            "activitycount": 2,
            "accesslevel": 1,
            "lastupdate": null
        },
        {
            "id": "20101125000677202",
            "activityid": "20101125000677202",
            "objectid": 6772,
            "date": "2010-11-25",
            "changedate": "2013-03-06T14:48:57-05:00",
            "activitytype": "pageviews",
            "activitycount": 2,
            "accesslevel": 1,
            "lastupdate": null
        }
    ]
}
```

## Get Activity

`GET /activity/ACTIVITY_ID` will get the full record of the specified activity.


| Field | Description |
| :--------- | :----- |
| id | The activity record's identifier, a string rather than a number. It encodes the date and the object, so it is stable across refreshes but is not a counter and should not be treated as one |
| activityid | The same value as `id`, kept for callers that read it |
| objectid | The [object](object.md) the activity belongs to |
| date | The day the activity happened |
| changedate | When the activity record itself was last changed on our side. This moves independently of `date`: a view recorded in 2010 can carry a `changedate` years later if the record was revised |
| activitytype | One of the types described above |
| activitycount | How many times it happened that day |
| accesslevel | 1 for records anyone can see. Every activity record is currently public |
| lastupdate | When the record was last republished. Often `null` here, because activities are refreshed as a whole rather than record by record — see [keeping data in sync](sync.md) |


#### Examples

> https://api.harvardartmuseums.org/activity/20130314000677203    
> Returns the full record for activity with the ID number 20130314000677203.

#### Response

```json
{
    "id": "20130314000677203",
    "activityid": "20130314000677203",
    "objectid": 6772,
    "date": "2013-03-14",
    "changedate": "2013-03-25T12:02:25-04:00",
    "activitytype": "uniquepageviews",
    "activitycount": 1,
    "accesslevel": 1,
    "lastupdate": null
}
```
