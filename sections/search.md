# Search

There are four ways to search the collections data.

| Parameter | What it does | Available on |
| :--------- | :----- | :----- |
| q | A field-scoped query in [Elasticsearch query string syntax](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-query-string-query) | every resource |
| keyword | A plain-language search run across many preselected fields at once | object, image, exhibition, publication, gallery, video, audio |
| match | Controls how many `keyword` terms must match | object, image, exhibition, publication, gallery, video, audio |
| semantic | A natural language search that finds records by meaning | object, image, exhibition, publication, gallery, video, audio |

## Keyword search

The `keyword` parameter is the simplest way to search. Hand it a word or a phrase and it searches a broad set of fields, scoring records so the strongest matches come back first.

> https://api.harvardartmuseums.org/object?keyword=van+gogh  
> Finds objects connected to van Gogh, with the closest matches first.  

On the object resource, `keyword` searches titles, artist names, description, classification, culture, period, century, worktype, medium terms, support terms, technique, provenance, creditline, medium, commentary, label text, object number, contextual text, exhibition titles, marks, places, gallery names, and group names.

On the image resource it searches description, caption, and the entries in `descriptions`, some of which are written by a model rather than by a person. Keyword search on images is therefore not AI-free. See the [AI section](https://github.com/harvardartmuseums/api-docs/blob/master/sections/ai.md). 

On the exhibition and publication resources it searches titles, description, and the names of people connected to the exhibition or publication.

On the gallery resource it searches gallery names, gallery numbers, themes, donor names, and label text. The display name is not searched: it is a composite that repeats the level, room number, donor name and gallery name, so searching it would match every gallery on words like "room" and "level". A gallery number reaches the same record through `gallerynumber`.

On audio and video resources it searches descriptions.

On the object resource, keyword search tolerates small misspellings, so `keyword=Monett` still finds Monet and `keyword=Winthorp` still finds Winthrop. The image, exhibition, publication, gallery, audio, and video resources match terms exactly.

#### Requiring some or all of the terms

By default every term you supply must match. Set `match=any` to find records matching at least one term instead. Records matching more of your terms rank higher.

> https://api.harvardartmuseums.org/object?keyword=paintings+flowers+Japanese  
> Finds objects matching all three terms.  
>   
> https://api.harvardartmuseums.org/object?keyword=paintings+flowers+Japanese&match=any  
> Finds objects matching any one of the three terms. Returns a much larger result set.  

`match` is available on the object, image, exhibition, publication, gallery, video, and audio resources. It accepts `all` (the default) or `any`.

#### Advanced keyword syntax

If your search string contains any of the operators below, `keyword` switches to a precise query mode and the whole string is interpreted as a query rather than as a bag of words.

| Operator | Meaning | Example |
| :--------- | :----- | :----- |
| `*` | Match zero or more characters | `straus.918.*` |
| `?` | Match a single character | `pa?nting` |
| `"` | Match an exact phrase | `"oil on canvas"` |
| `~` | Fuzzy or proximity match | `"oil canvas"~3` |
| `AND` `OR` `NOT` | Boolean operators, written in capitals | `Monet OR Renoir` |
| `-` | Exclude a term | `porcelain -Chinese` |
| `FIELD:VALUE` | Restrict a term to one field. A colon alone does not switch on precise mode, so pair it with another operator — the example below uses quotes | `exhibitions.title:"van gogh"` |

> https://api.harvardartmuseums.org/object?keyword=porcelain+NOT+Chinese  
> Finds objects matching porcelain but excludes those matching Chinese.  
>   
> https://api.harvardartmuseums.org/object?keyword=Monet+OR+Renoir  
> Finds objects matching either artist.  

Two things to know about this mode:

* **`match` has no effect here.** Terms are combined with AND unless you say otherwise with an explicit operator.
* **Leading wildcards are rejected.** `*.newman` will not run. Wildcards must appear somewhere other than the first character.

## Semantic search

**AI-assisted.** Semantic search matches and ranks with a model rather than by word matching, and on some resources the text it reads is itself machine-written. See the [AI section](https://github.com/harvardartmuseums/api-docs/blob/master/sections/ai.md).

The `semantic` parameter searches by meaning rather than by matching words, so you can describe what you are looking for in ordinary language and find records that never use your words.

> https://api.harvardartmuseums.org/object?semantic=a+quiet+domestic+scene+with+afternoon+light  
> Finds objects whose descriptive text conveys that idea.  

Semantic search reads the prose attached to a record. What that means differs by resource.

| Resource | Text searched |
| :--------- | :----- |
| object | summaries, commentary, label text, contextual text, technical details, image descriptions, and discovery hooks |
| image | image descriptions |
| exhibition | description, short description, and image descriptions |
| publication | description, short description, and image descriptions |
| gallery | label text |
| video | description |
| audio | description |

Some of that text is machine-written. On the object resource, summaries and discovery hooks are written by a language model, and the image descriptions read on the object, exhibition, and publication resources may be. The commentary, label text, contextual text, and technical details are written by people. If you want to keep model-written text out of your search entirely, use `keyword` or `q` instead.

On any other resource the `semantic` parameter is ignored and the request runs as though you had not supplied it.

## Hybrid search

Supplying `semantic` together with `keyword` or `q` runs both searches and fuses the two result sets, so you get records that match your words and records that match your meaning, interleaved by rank. This is the one case where two search parameters genuinely work together.

> https://api.harvardartmuseums.org/object?keyword=landscape&semantic=a+storm+gathering+over+open+water  
> Blends a keyword search for landscape with a semantic search for the scene described.  

All of the usual filters still apply in hybrid mode, so you can narrow a hybrid search by century, classification, culture, and anything else.

**Part of a hybrid ranking is model-derived**, even though your keyword query is not. Drop the `semantic` parameter to get a purely lexical result set.

#### Current limitations

* `sort` does not work in hybrid mode. Omit it and use the fused relevance order.
* `sort=random` is ignored whenever `semantic` is in play.
* Paging is approximate. See the note on `next` in the [paging section](https://github.com/harvardartmuseums/api-docs#paging-through-data) of the main documentation.

## Highlighting matches

Add `highlight=1` to any request to find out *why* a record matched. Each record gains a `_highlight` block naming the fields that matched and showing the matched text wrapped in `<em>` tags.

Highlighting is an expensive parameter. Your queries will run slower with it. So use it sparingly.

> https://api.harvardartmuseums.org/object?keyword=shipwreck&highlight=1  
> Returns matching objects along with the text that matched.  

```json
"_highlight": {
    "titles.title": [
        "The <em>Shipwreck</em>"
    ],
    "description": [
        "a study for the larger <em>shipwreck</em> composition"
    ]
}
```

#### Tips and tricks

* `keyword` and `q` are alternatives to each other. If you supply both, `keyword` is used and `q` is ignored.
* Use `q` when you know the field you want and `keyword` when you do not.
* A `q` with no field named searches every text field in the index, so what it covers shifts when the underlying data changes shape. `keyword` searches a fixed, curated list and is the stable choice.
* Searching and filtering are independent. Any search parameter can be combined with any filter parameter.
* URL encode your search strings. Spaces become `+` or `%20`, and `&` becomes `%26`.
* Quote a phrase to keep its words together. `keyword="still life"` is far narrower than `keyword=still+life`.
