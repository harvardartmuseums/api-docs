# Sync

Every record carries two fields that exist to answer one question: has this changed since I last looked? Use them to keep a local copy of the data in step with ours without refetching everything.

| Field | Description |
| :--------- | :----- |
| md5 | A fingerprint of the record. A different value means the underlying core data changed. |
| lastupdate | When the record was last republished. Empty until the record changes for the first time. |

Both fields are included in every response by default, so you do not have to ask for them. Every endpoint carries `lastupdate`. Every endpoint except [annotation](https://github.com/harvardartmuseums/api-docs/blob/master/sections/annotation.md) and [activity](https://github.com/harvardartmuseums/api-docs/blob/master/sections/activity.md) also carries `md5`.

`md5` tells you *whether* the core record itself changed; `lastupdate` tells you *when* anything about it changed. They are not the same question, and they do not always move together.

**The fingerprint covers the record's own fields, not the lists attached to it.** A record's images, people, exhibitions, colors, and other attached lists are tracked separately. When one of those changes — a new image, a changed attribution, a new exhibition link — the record is republished and `lastupdate` moves, but `md5` stays exactly as it was.

So the two serve different purposes:

* **`lastupdate` catches everything.** It is the only field that moves for a change to an attached list.
* **A changed `md5` tells you the core fields moved**, which is a narrower and more precise signal — but only against a fingerprint you stored earlier.

In practice, follow `lastupdate`: it is the only signal that catches every change. Store the fingerprint alongside it, and when `lastupdate` moves while the fingerprint has not, you know the change was to an attached list rather than to the core record — so you can refetch just that part. Tracking fingerprints *instead of* `lastupdate` will silently miss a newly attached image.

## Watching records you already have

Most applications are built around a known set of records: the objects in an exhibition microsite, the people in a research project, a gallery's worth of images. To keep those current, ask for their fingerprints and compare them with the ones you stored last time.

The `id` parameter takes a pipe separated list, so you can check an entire set in a single request.

> https://api.harvardartmuseums.org/object?id=299843|230942|55320&fields=objectid,md5&size=3  
> Returns just the identifier and fingerprint for three specific objects.  

```json
"records": [
    {
        "id": 55320,
        "objectid": 55320,
        "imagepermissionlevel": 0,
        "accesslevel": 1,
        "md5": "da0627f88c4c815fe6dde1340577bb60"
    },
    {
        "id": 230942,
        "objectid": 230942,
        "imagepermissionlevel": 0,
        "accesslevel": 1,
        "md5": "5556025d8b444c12216ee29544d722cb"
    },
    {
        "id": 299843,
        "objectid": 299843,
        "imagepermissionlevel": 0,
        "accesslevel": 1,
        "md5": "76cbac37e63abf73971d96fbcb5a2d11"
    }
]
```

`id`, `imagepermissionlevel`, and `accesslevel` come back whether or not you ask for them. Every `fields` request carries those three, because the API needs them to decide what it is allowed to hand you.

Any fingerprint that differs from your stored copy marks a record worth refetching in full. Everything else you can leave alone.

Set `size` to at least the number of identifiers you send, and keep each batch within a single page of results. Records are not returned in the order you list them, so match them up by identifier rather than by position.

This approach keeps working across a rebuild of the data, and it tells you about a record you care about even when a great many other records changed at the same time.

It has one blind spot, and it is worth knowing before you rely on it: a fingerprint only covers the record's own fields. If an object gains an image, or a person's role on it changes, the fingerprint will not move. Check `lastupdate` alongside it if attached lists matter to you.

## Watching a whole resource

If you are following everything rather than a fixed set, ask for what has changed since your last run. `lastupdate` is a date field, so you can give it a range through the `q` parameter.

> https://api.harvardartmuseums.org/object?q=lastupdate:[2026-11-01 TO *]&size=100  
> Finds objects republished on or after 1 November 2026.  
>   
> https://api.harvardartmuseums.org/object?q=lastupdate:[2026-11-01 TO *]&sort=lastupdate&sortorder=asc&size=100  
> The same request in the order the changes happened, which makes it easy to record where you stopped.  

Store the highest `lastupdate` you have seen and use it as the lower bound next time. Records whose `lastupdate` is empty have not changed since the data was first loaded.

Because the data is refreshed daily, polling more than once a day gains you nothing.

## Auditing a full copy

If you hold a copy of an entire resource, the same fingerprint comparison scales up. Page through the whole set asking only for identifiers and fingerprints, and refetch just the records that differ.

> https://api.harvardartmuseums.org/object?fields=objectid,md5&size=100  
> Returns a lightweight list you can diff against your own copy.  

You can also look up a single fingerprint.

> https://api.harvardartmuseums.org/object?q=md5:4eb5a1584d9cd69524ada49c063cf2ed  
> Finds the record carrying that fingerprint.  

A full sweep of the object endpoint is about 2,500 requests at 100 records per page, so treat it as an occasional audit rather than a daily job. Watch `lastupdate` day to day and sweep fingerprints when you want to be sure.

## Things to know

**The fingerprint is ours, not yours.** It is computed on our side from the source record before we prepare it for the API. You cannot recreate it from the data you receive, so use it only to compare one of our values against another of our values.

**A record can change without looking any different.** The fingerprint covers source data that may never reach the API, or that your API key is not permitted to see. You will occasionally refetch a record and find it identical to the copy you already had. That is expected.

**A record can look different without the fingerprint moving.** Besides the attached lists described above, `rank` is deliberately left out of the fingerprint: it is a position across the whole collection, so it shifts for a great many records whenever any one of them moves, and including it would mark almost everything as changed every day.

**Fingerprints are not stable forever.** They describe the shape of the core source record as well as its content, so when we add, remove, or restructure a field, every fingerprint in that dataset changes even though nothing about the artwork did. The same is true after the data is rebuilt from scratch. When that happens, a great many records will look changed at once, and `lastupdate` may be empty across the board or set to the same moment for everything.

Treat a sudden collection-wide change as a signal to re-baseline rather than as thousands of real edits. If you are unsure, [ask us](https://github.com/harvardartmuseums/api-docs/issues).

#### Tips and tricks

* Use `fields` to keep sync requests small. `fields=objectid,md5` returns a fraction of the bytes of a full record.
* Checking a known set of records by `id` is cheaper and more reliable than scanning a whole resource. Prefer it whenever you know which records you care about.
* Combine change tracking with any filter. `q=lastupdate:[2026-11-01 TO *]&classification=Paintings` watches only the part of the collection you care about.
* `size=0` with a `lastupdate` range is a quick way to count how much has changed before you fetch any of it.
* For [annotation](https://github.com/harvardartmuseums/api-docs/blob/master/sections/annotation.md) and [activity](https://github.com/harvardartmuseums/api-docs/blob/master/sections/activity.md), which have no fingerprint, use `lastupdate` together with each endpoint's own filters.
