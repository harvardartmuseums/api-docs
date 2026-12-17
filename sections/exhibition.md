# Exhibition

Contains information on past exhibitions as documentation of an object’s exhibition history and current and/or upcoming exhibitions.

## Get exhibitions

`GET /exhibition` will get all exhibitions affiliated with the museums collections.

Include one or more of the following parameters to filter the items.

| Parameter | Value |
| :--------- | :----- |
| apikey | YOUR API KEY ***required*** |
| q | FIELD:VALUE (see [Elasticsearch Query String syntax](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-query-string-query) for more options) |
| semantic | a natural language description of what you are looking for; see the [search section](https://github.com/harvardartmuseums/api-docs/blob/master/sections/search.md) |
| size | 0-9+ |
| page | 0-9+ |
| sort | FIELD NAME or "chronological" or "random" or "random:[SEED NUMBER]" |
| sortorder | asc or desc |
| fields | comma separated list of data fields you want in the output |
| aggregation |  see [Elasticsearch aggregations](https://www.elastic.co/docs/explore-analyze/query-filter/aggregations) |
| facets | "all" or a comma separated list of facet names |
| facet_size | 0-9+; the number of values returned per facet; default is 10, maximum is 100 |
| id | pipe separated list of record IDs |
| hasimage | 0 or 1 |
| keyword | a keyword search string; this parameter searches exhibition titles, description, and people names related to the creation of the exhibition |
| match | "all" or "any"; controls how many keyword terms must match; default is "all" |
| venue | “HAM” or "external" or "-HAM" or "any" or "none" or VENUE ID or pipe separated list of VENUE IDs or VENUE FULLNAME |
| gallery | GALLERY NUMBER or pipe separated list of gallery numbers or "any" or "none" |
| floor | FLOOR NUMBER or pipe separated list of floor numbers or "any" or "none" |
| person | PERSON ID or pipe separated list of PERSON IDs or PERSON NAME or "any" or "none" |
| status | “current”, “past”, “upcoming” |
| exact_title | EXACT URL ENCODED TITLE |
| before | YYYY-MM-DD or “begindate:YYYY-MM-DD” or “enddate:YYYY-MM-DD” or “temporalorder:1234” |
| after | YYYY-MM-DD or “begindate:YYYY-MM-DD” or “enddate:YYYY-MM-DD” or “temporalorder:1234” |
| image | IMAGE ID or pipe separated list of IMAGE IDs or RENDITION NUMBER or "any" or "none" |
| video | VIDEO ID or pipe separated list of VIDEO IDs or VIDEO DESCRIPTION or "any" or "none" |

**AI-assisted.** The `semantic` parameter ranks with a model rather than by matching words, and the text it reads includes machine-written image descriptions. Use `keyword` or `q` to search without it. See the [AI section](https://github.com/harvardartmuseums/api-docs/blob/master/sections/ai.md).

#### Examples

> https://api.harvardartmuseums.org/exhibition?venue=HAM  
> Returns all records for exhibitions that take place at a Harvard Art Museums venue. 

> https://api.harvardartmuseums.org/exhibition?venue=-HAM  
> Returns the exhibitions that never showed at a Harvard Art Museums venue.

> https://api.harvardartmuseums.org/exhibition?venue=external  
> Returns the exhibitions that showed somewhere other than a Harvard Art Museums venue, including those that showed at both.

> https://api.harvardartmuseums.org/exhibition?gallery=3610  
> Returns all records for exhibitions that were held in gallery 3610.

> https://api.harvardartmuseums.org/exhibition?gallery=3610&status=past  
> Returns the exhibitions in gallery 3610 that have already closed.

> https://api.harvardartmuseums.org/exhibition?floor=3  
> Returns all records for exhibitions that were held in a gallery on level 3.

> https://api.harvardartmuseums.org/exhibition?sort=venues.galleries.gallerynumber&sortorder=asc  
> Returns the records ordered by gallery number.

#### Response

```json
{
    "info": {
        "totalrecordsperquery": 2,
        "totalrecords": 470,
        "pages": 235,
        "page": 1,
        "next": "https://api.harvardartmuseums.org/exhibition?venue=HAM&size=2&page=2",
        "responsetime": "7 ms"
    },
    "records": [
        {
            "id": 225,
            "lastupdate": "2015-09-17T08:43:08-0400",
            "title": "Colors of the Caucasus",
            "temporalorder": 2785,
            "exhibitionid": 225,
            "description": null,
            "venues": [
                {
                    "ishamvenue": 1,
                    "venueid": 10615,
                    "name": "Harvard University Art Museums",
                    "zipcode": "02138",
                    "state": "MA",
                    "address1": "32 Quincy Street",
                    "address2": null,
                    "begindate": "1990-06-16",
                    "enddate": "1990-09-09",
                    "fullname": "Harvard University Art Museums",
                    "city": "Cambridge",
                    "country": null
                }
            ],
            "begindate": "1990-06-16",
            "enddate": "1990-09-09",
            "shortdescription": null
        },
        {
            "primaryimageurl": "http://nrs.harvard.edu/urn-3:huam:GS04997_dynmc",
            "venues": [
                {
                    "ishamvenue": 1,
                    "venueid": 10615,
                    "name": "Harvard University Art Museums",
                    "zipcode": "02138",
                    "state": "MA",
                    "address1": "32 Quincy Street",
                    "address2": null,
                    "begindate": "1995-06-03",
                    "enddate": "1996-05-05",
                    "fullname": "Harvard University Art Museums",
                    "city": "Cambridge",
                    "country": null
                }
            ],
            "shortdescription": null,
            "id": 249,
            "lastupdate": "2015-09-17T08:43:08-0400",
            "title": "David Smith: \"This work is my identity\"",
            "temporalorder": 3045,
            "exhibitionid": 249,
            "description": null,
            "poster": {
                "caption": null,
                "imageurl": "http://nrs.harvard.edu/urn-3:huam:GS04997_dynmc"
            },
            "images": [
                {
                    "date": "2010-11-17",
                    "copyright": null,
                    "imageid": 400027,
                    "format": "image/jpeg",
                    "caption": null,
                    "description": null,
                    "technique": null,
                    "renditionnumber": "GS04997",
                    "displayorder": 1,
                    "baseimageurl": "https://nrs.harvard.edu/urn-3:huam:GS04997_dynmc",
                    "alttext": null,
                    "width": 1024,
                    "height": 712
                }
            ],
            "enddate": "1996-05-05",
            "begindate": "1995-06-03"
        }
    ]
}
```

#### Venues

An exhibition records a venue for each place it was shown, and `ishamvenue` marks the ones the museums operate. `venue` reads them.

`venue=HAM` returns the exhibitions shown at a Harvard Art Museums venue. `venue=-HAM` returns every exhibition it does not: those held only elsewhere, and those with no venue recorded, which did not take place here either.   

`venue=external` asks a different question. It asks whether *a* venue is somewhere other than ours, so a touring exhibition that opened here and went on to the Metropolitan Museum of Art answers to `venue=HAM` and `venue=external` both. Use `-HAM` when you want the exhibitions the museums had no part in showing, and `external` when you want the stops made elsewhere.

`venue=any` returns the exhibitions with a venue recorded and `venue=none` the 445 without one. A venue id, a pipe separated list of ids, or a venue's full name each select particular venues, but an id and a name are not interchangeable. `venue=13750` returns the 110 exhibitions recorded against that venue; `venue=The Metropolitan Museum of Art` returns 112, because a second venue id carries the same name. Venue names are not normalised, and one institution can hold several ids — the Fogg is `fullname` “Fogg Art Museum” under one and “Fogg Museum” under another. Use an id when you mean one venue, and `venue=HAM` when you mean the museums.

Because `venue`, `status` and `gallery` each describe a single venue, combining them asks one venue to satisfy all of them at once: `venue=external&status=current` means an exhibition open now at a venue that is not ours. `venue=-HAM` is the exception, since it is a statement about every venue rather than one of them, so it combines as a separate condition.

#### Galleries

An exhibition held at a Harvard Art Museums venue may record the galleries it occupied. They appear on the venue, as `venues[].galleries`:

```json
"venues": [
    {
        "venueid": 55780,
        "ishamvenue": 1,
        "begindate": "2026-10-23",
        "enddate": "2027-01-10",
        "galleries": [
            {
                "gallerynumber": "1120",
                "galleryid": "1120",
                "floor": "1",
                "name": "Modern and Contemporary Art",
                "displayname": "Level 1, Room 1120, Arthur and Toni Rembe Rock Galleries, Modern and Contemporary Art",
                "donorname": "Arthur and Toni Rembe Rock Galleries"
            }
        ]
    }
]
```

Use `gallery` to search them. `gallery=3610` returns the exhibitions held in that gallery, `gallery=3610|1120` returns the exhibitions in either, `gallery=any` returns every exhibition with a gallery recorded, and `gallery=none` returns the rest.

`floor` reads the same records: `floor=3` returns the exhibitions held in a gallery on level 3, `floor=1|3` returns either, and `any` and `none` behave as they do for `gallery`. Because a floor is only known where a gallery is, `floor=any` and `gallery=any` return the same records.

A floor has to be a number. `floor=abc` is answered with a 400 rather than an empty result set, as it is on the [gallery endpoint](https://github.com/harvardartmuseums/api-docs/blob/master/sections/gallery.md). `gallery` differs on purpose: a gallery number is text, so an unrecognised one is a valid search that happens to match nothing.

Gallery numbers are recorded only for Harvard Art Museums venues, so `gallery` already implies `venue=HAM`; adding both changes nothing. Combining `gallery` with `venue` or `status` describes a single venue, so `gallery=3610&status=current` means that one venue is both open now and includes gallery 3610.

Most exhibitions carry no gallery. The museums began recording them with the current building's numbering, so the parameter is most useful for recent and current exhibitions. Use the [gallery endpoint](https://github.com/harvardartmuseums/api-docs/blob/master/sections/gallery.md) for details about a gallery itself.

#### Facets

Facets are shortcuts to aggregations. The `aggregation` parameter requires you to write Elasticsearch syntax. The `facets` parameter takes a plain list of names and returns counts already matched up to the filter parameter you would use to drill down.

| Facet name | Counts by | Drill down with |
| :--------- | :---------- | :-------------- |
| gallery | gallery number | gallery |
| floor | the floor the gallery is on | floor |

> https://api.harvardartmuseums.org/exhibition?facets=gallery

```json
"facets": {
    "gallery": {
        "values": [
            {"value": "3610", "count": 38, "active": false},
            {"value": "3600", "count": 30, "active": false},
            {"value": "3500", "count": 25, "active": false},
            {"value": "3620", "count": 12, "active": false},
            {"value": "5000", "count": 12, "active": false},
            {"value": "1120", "count": 3, "active": false},
            {"value": "1510", "count": 2, "active": false},
            {"value": "2570", "count": 2, "active": false},
            {"value": "1600", "count": 1, "active": false},
            {"value": "1610", "count": 1, "active": false}
        ],
        "missing": 5095,
        "other": 1
    }
}
```

| Field | Description |
| :--------- | :----- |
| value | the gallery number being counted |
| count | the number of records in the current result set with that value |
| active | true when this value is one you are already filtering on |
| missing | the number of records in the result set with no gallery recorded |
| other | the sum of the counts of the values beyond those returned; raise `facet_size` to see more of them. An exhibition that occupied several galleries is counted once per gallery, so the counts can add up to more than the number of records |

By default the facet returns its ten most common values. Use `facet_size` to ask for more, up to 100.

Both facets are ordered by count, not by value, so `floor` leads with the busiest level rather than level 1. Sort on `value` if you want them in building order.

## Get exhibition

`GET /exhibition/EXHIBITION_ID` will get detailed info about a specific exhibition.

**createdate** describes the date and time the record was created in the museum's electronic catalogue system   

**exhibitionid** describes the numeric unique identifier for a record    

**url** is the exhibition's page on the museums website. Every exhibition has one    

**htmldescription** and **textiledescription** carry the same text as **description**, marked up as HTML and as [Textile](https://textile-lang.com/) respectively. Use **description** for plain text. They are present on roughly 275 of the 5,200 exhibitions, so expect them to be missing more often than not    

#### Examples

> https://api.harvardartmuseums.org/exhibition/4236  
> Returns the full record for the exhibition “In Harmony: The Norma Jean Calderwood Collection of Islamic Art”.

#### Response

```json
{
    "exhibitionid": 4236,
    "title": "In Harmony: The Norma Jean Calderwood Collection of Islamic Art",
    "begindate": "2013-01-31",
    "enddate": "2013-06-01",
    "description": "This special exhibition showcases some 150 works from the Norma Jean Calderwood Collection of Islamic Art. Largely unpublished and little known, the collection includes important objects from the Persian cultural sphere, such as luxury glazed ceramics of the early Islamic era, illustrated manuscripts of medieval epic poems, and lacquerware of the early modern era. Among the manuscripts are folios of the Shahnama, by Firdawsi, and the Khamsa, by Nizami. The accompanying catalogue, published by the Harvard Art Museums and distributed by Yale University Press, offers illustrated entries and nine essays written by distinguished scholars and conservation scientists from a broad range of specialties. Curated by Mary McWilliams, Norma Jean Calderwood Curator of Islamic and Later Indian Art, Division of Asian and Mediterranean Art, Harvard Art Museums.\r\nIn Harmony marks the first time the museums are using an augmented reality app called Layar in the galleries. The free app, available for iPhone, iPad, or Android devices, gives visitors access to audio, video, and web links for several objects on display. \r\n\r\nSpecial docent-led tours of the exhibition will be offered on Wednesdays, February 13–May 29, 2013. These tours start in the Sackler Museum lobby at 2pm, last approximately an hour, and are included with admission. Special notice: The docent tour of In Harmony on Wednesday, May 1, has been canceled.\r\nIn conjunction with Harvard's Arts First celebration, special talks by undergraduate students on selected artworks in the exhibition will be given on Saturday, April 27, 2013, 11am to noon and 1pm to 2pm. Please note that attendance for these talks is limited and included with admission.\r\nThis exhibition and its accompanying catalogue have been made possible through the generous support of the late Stanford Calderwood.",
    "shortdescription": "A brilliant display of some 150 objects from the Persian cultural sphere, including fine ceramics, illustrated manuscripts, drawings, and lacquerware.",
    "temporalorder": 3971,
    "id": 4236,
    "lastupdate": "2015-09-17T08:43:09-0400",
    "primaryimageurl": "http://nrs.harvard.edu/urn-3:HUAM:61350_dynmc",
    "poster": {
        "caption": "interior",
        "imageurl": "http://nrs.harvard.edu/urn-3:HUAM:61350_dynmc"
    },
    "images": [
        {
            "date": "2003-05-06",
            "copyright": "President and Fellows of Harvard College",
            "imageid": 54323,
            "format": "image/jpeg",
            "caption": "interior",
            "description": null,
            "technique": null,
            "renditionnumber": "61350",
            "displayorder": 1,
            "baseimageurl": "https://nrs.harvard.edu/urn-3:HUAM:61350_dynmc",
            "alttext": null,
            "width": 2382,
            "height": 2400
        }
    ],
    "publications": [
        {
            "title": "In Harmony: The Norma Jean Calderwood Collection of Islamic Art",
            "primaryimageurl": null,
            "description": "<P>Mary McWilliams, with essays by Jessica Chloros and Katherine Eremin, Walter B. Denny, Penley Knipe, Oya Pancaroğlu, David J. Roxburgh, Sunil Sharma, Anthony B. Sigel, and Marianna Shreve Simpson<BR>ISBN 978-1-891771-62-0<BR>Available January 2013<BR>304 pages, 9 1/4 x 12 in.<BR>341 color illustrations<BR>Hardcover, $75.00<BR>With slipcase<BR>Published by the Harvard Art Museums<BR>Distributed by Yale University Press</P>\r\n<P>Winner, American Institute of Graphic Arts (AIGA) Best of New England (BoNE) 2013 Award</P>\r\n<P>A major philanthropist from the Boston area, Norma Jean Calderwood assembled an extensive collection of Islamic art, ranging from austere and powerful epigraphic ceramics of the 9th and 10th centuries to the introspective realism of late-19th-century portraiture. With more than ﬁfty pieces of ceramics, the collection represents every signiﬁcant period and technique in Persian pottery. It has particular strength in illustrations of the greatest epic poem in the Persian language, the Shahnama (Book of Kings) by Abu’l-Qasim Firdawsi, and also includes beautiful examples of album painting, drawing, and calligraphy.</P>\r\n<P>Nine essays by diverse experts explore issues of conservation as well as the cultural and historical signiﬁcance of various objects in this largely unpublished collection. Topics include the inﬂuence of calligraphic line and physical gesture on Safavid drawings; ﬁgurative imagery on Iranian ceramics; and what cobalt pigment reveals about an object’s origins.</P>\r\n<P>Mary McWilliams is Norma Jean Calderwood Curator of Islamic and Later Indian Art, Harvard Art Museums; Jessica Chloros is Assistant Objects Conservator, Isabella Stewart Gardner Museum; Walter B. Denny is Professor of Art History, University of Massachusetts, Amherst; Katherine Eremin is Patricia Cornwell Conservation Scientist, Straus Center for Conservation and Technical Studies, Harvard Art Museums; Penley Knipe is Philip and Lynn Straus Conservator of Works of Art on Paper, Straus Center for Conservation and Technical Studies, Harvard Art Museums; Oya Pancaroğlu is Associate Professor of History, Boğaziçi University; David J. Roxburgh is Prince Alwaleed Bin Talal Professor of Islamic Art History, Harvard University; Sunil Sharma is Associate Professor of Persianate and Comparative Literature, Boston University; Anthony B. Sigel is Conservator of Objects and Sculpture, Straus Center for Conservation and Technical Studies, Harvard Art Museums; and Marianna Shreve Simpson is an independent scholar.</P>",
            "publicationplace": "Cambridge, MA",
            "publicationyear": 2013,
            "format": "Exhibition Catalogue",
            "publicationid": 19939,
            "shortdescription": "<P>Mary McWilliams, with essays by Jessica Chloros and Katherine Eremin, Walter B. Denny, Penley Knipe, Oya Pancaroğlu, David J. Roxburgh, Sunil Sharma, Anthony B. Sigel, and Marianna Shreve Simpson</P>\r\n<P>Hardcover, $75.00</P>",
            "publicationdate": "2013"
        }
    ],
    "venues": [
        {
            "ishamvenue": 1,
            "zipcode": "02138",
            "name": "Arthur M. Sackler Museum",
            "venueid": 55780,
            "state": "MA",
            "address1": "485 Broadway",
            "address2": null,
            "enddate": "2013-06-01",
            "begindate": "2013-01-31",
            "fullname": "Harvard Art Museums",
            "country": "USA",
            "city": "Cambridge"
        }
    ],
    "videos": [
        {
            "description": "Installation of “In Harmony: The Norma Jean Calderwood Collection of Islamic Art”",
            "videoid": 418142,
            "primaryurl": "https://vimeo.com/58321192"
        },
        {
            "description": "Re-creation of a Medieval Ceramic Sweetmeat Dish from Iran",
            "videoid": 427454,
            "primaryurl": "https://vimeo.com/58571319"
        },
        {
            "description": "Opening Lecture: In Harmony: The Norma Jean Calderwood Collection of Islamic Art",
            "videoid": 446800,
            "primaryurl": "https://vimeo.com/59683170"
        }
    ]
}
```