# Image

Contains information on the images produced by and associated with the Harvard Art Museums. 

## Get Images

`GET /image` will get all images.

Include one or more of the following parameters to filter the items.

| Parameter | Value |
| :--------- | :----- |
| apikey | YOUR API KEY ***required*** |
| q | FIELD:VALUE (see [Elasticsearch Query String syntax](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-query-string-query) for more options) |
| semantic | a natural language description of what you are looking for; see the [search section](https://github.com/harvardartmuseums/api-docs/blob/master/sections/search.md) |
| size | 0-9+ |
| page | 0-9+ |
| sort | FIELD NAME or "random" or "random:[SEED NUMBER]" |
| sortorder | asc or desc |
| fields | comma separated list of data fields you want in the output |
| aggregation |  see [Elasticsearch aggregations](https://www.elastic.co/docs/explore-analyze/query-filter/aggregations) |
| id | pipe separated list of record IDs |
| keyword | a keyword search string; searches image descriptions and captions. Some of the descriptions are machine-written, so this is not an AI-free search; see the [AI section](https://github.com/harvardartmuseums/api-docs/blob/master/sections/ai.md) |
| match | "all" or "any"; controls how many keyword terms must match; default is "all" |

#### Examples

> https://api.harvardartmuseums.org/image?q=width:>2000  
> Finds all images that are wider than 2000 pixels.  
>   
> https://api.harvardartmuseums.org/image?keyword=seated+figure  
> Finds images whose description or caption mentions a seated figure.  
>   
> https://api.harvardartmuseums.org/image?semantic=a+crowded+street+at+night  
> Finds images matching that description by meaning rather than by words.  

#### Response

```json
{
    "info": {
        "totalrecordsperquery": 2,
        "totalrecords": 5274,
        "pages": 1056,
        "page": 1,
        "next": "https://api.harvardartmuseums.org/image?q=width%3A%3E2000&page=2&size=2",
        "responsetime": "5 ms"
    },
    "records": [
        {
            "id": 130722,
            "imageid": 130722,
            "fileid": 4880475,
            "caption": null,
            "alttext": null,
            "description": null,
            "copyright": "President and Fellows of Harvard College",
            "baseimageurl": "https://nrs.harvard.edu/urn-3:HUAM:48875_dynmc",
            "renditionnumber": "48875",
            "date": "1995-05-01",
            "height": 2550,
            "width": 2154,
            "accesslevel": 1,
            "format": "image/jpeg",
            "technique": "Kodak Ektapan",
            "lastupdate": "2020-07-17T06:22:49-0400"
        },
        {
            "id": 441758,
            "imageid": 441758,
            "fileid": 4968319,
            "caption": null,
            "alttext": null,
            "description": null,
            "copyright": "President and Fellows of Harvard College",
            "baseimageurl": "https://nrs.harvard.edu/urn-3:HUAM:755710",
            "renditionnumber": "755710",
            "date": "2014-06-02",
            "height": 1945,
            "width": 2450,
            "accesslevel": 1,
            "format": "image/jpeg",
            "technique": "Make:Sinar Photography AG;Model:Sinar CMV/ Sinarback eVolution 75H;Orientation:1;Software:Adobe Photoshop CS5 Macintosh;",
            "lastupdate": "2020-07-17T06:30:22-0400"
        }
    ]
}
```

## Get Image

`GET /image/IMAGE_ID` will get the full record of the specified image.

A record represents the concept of an image. An image can be represented by one or more files that are accessible via one or more services.

**createdate** describes the date and time the record was created in the museum's electronic catalogue system   

**imageid** describes the numeric unique identifier for a record    

**fileid** describes the unique numeric identifier for a file  

**accesslevel** describes the accessibility of a record  
0 – Restricted. Image record is restricted to certain API keys  
1 – Public. Image record is available to all API keys  

**renditionnumber** describes the unique name for the image; this often takes the form of a prefix + serial number; the prefix can provide hints as to when, why, and how we made the image   

**date** describes either the date of creation of the image record in our collections management system OR the date of creation of the image itself (this is very fuzzy data). It is stored as text rather than as a date, so sorting and range queries on it compare character by character  

**baseimageurl** describes the primary internet address for the image delivered via a [IIIF image delivery service](https://github.com/harvardartmuseums/api-docs#iiif)  

**format** describes the [media type/MIME type](https://www.iana.org/assignments/media-types/media-types.xhtml) of the image (typically image/jpeg)  

**alttext** describes the most relevant, prominent features or general characteristics of the image  
Written by a person. Present on roughly 3,000 images.  
 
**description** describes the image content in detail  
Written by a person. Do not confuse it with `descriptions` below: the two differ by a single letter, sit next to each other in the same record, and do not have the same provenance.  

**caption** describes the image, often listing more technical information about the view (recto, verso, profile, 3/4 view)  
Written by a person. Values are short view notes such as "detail left" or "profile, 3/4 from below".  

**descriptions** describes the content of the image, and may hold more than one account of it  
**AI-generated.** This is a separate field from `description` above, and almost everything in it is machine-written. The field can carry human-written entries, so each one records the `method` that produced it and the `author`, which together tell you which is which. Machine-written entries are generated in large automated batches and are not reviewed individually, so treat them as an aid to discovery, not as curatorial statements. See the [AI section](https://github.com/harvardartmuseums/api-docs/blob/master/sections/ai.md).  

`method` - is how the description was produced, the majority will be set as 'ai-synthesis'  
`author` - is who wrote the description, a person or a model  
`createdate` - is the date the description was generated by the author   
`text` - is the text written by the author  

Machine-written descriptions are present on roughly >95% of images a standard API key can see, so in practice nearly every image has one.

Here are the human-written and machine-written fields side by side on image 131842, with both long values abridged.

```json
"alttext": "Drawing of head of girl facing the viewer",
"description": "The image for this drawing is black and white. A girl is pictured from the shoulders up. She faces the viewer directly. She has very large, wide-set eyes, a prominent, straight nose, and full lips...",
"descriptions": [
    {
        "method": "ai-synthesis",
        "author": "us.anthropic.claude-haiku-4-5-20251001-v1:0",
        "createdate": "2026-09-26T17:07:10-04:00",
        "text": "This is a black and white portrait drawing executed in pencil or charcoal, likely from 1880, rendered in a soft, atmospheric style characteristic of Pre-Raphaelite or Symbolist art from the late 19th century..."
    }
]
```

The difference is worth looking at. The human `description` says what is in the picture and stops. The machine entry goes on to date the work, place it in a movement, and read a signature it is not sure about, offering four possibilities. None of that is verified, and it is why these are an aid to discovery rather than a curatorial statement.

**technique** describes the photography equipment and software used during the production of the image  

**colors** describes the colors programmatically extracted from the image  
An image may have zero or more colors. The color of each pixel is read and then sorted in to buckets. Brightness and gradient variants are reduced so similar colors group together, and to keep the number of buckets under 20. Then those colors are mapped to the [museums' color palette](https://github.com/harvardartmuseums/api-docs/blob/master/sections/spectrum.md), the CSS3 color listing, and hue names.  

`percent` - is the amount, between the range of 0 to 1, of the color found in the image  
`color` - is the color found in the image  
`spectrum` - is the closest match of the color value to the museums' design color [spectrum](https://github.com/harvardartmuseums/api-docs/blob/master/sections/spectrum.md)  
`css3` - is the closest match to the colors listed in the [CSS3 color module specification](https://www.w3.org/TR/css3-color/)  
`hue` - is the color value mapped to the name of a hue (Red, Orange, Yellow, Green, Blue, Violet, Brown, Grey, Black, White)  

**embedding** describes the image as a vector produced by an image embedding model  
**AI-generated.** Where `colors` is read from the pixels by ordinary code, this is a model's reading of the whole picture, and it is what the `visual` signal of [get similar images](#get-similar-images) compares. See the [AI section](https://github.com/harvardartmuseums/api-docs/blob/master/sections/ai.md).  

`service` - is the name of the service that produced the vector  
`model` - is the vendor's identifier for the specific model, the same form of value that `model` on an [annotation](https://github.com/harvardartmuseums/api-docs/blob/master/sections/annotation.md) holds  

```json
"embedding": {
    "service": "cohere-embed-v4",
    "model": "global.cohere.embed-v4:0"
}
```

The vector itself is not returned. It is 1,024 numbers and would be larger than the rest of the record put together, so what a record carries is the account of what produced it. To use the vector, call [get similar images](#get-similar-images), which compares it for you.

The field is present only on images that have been through image embedding. So an absent `embedding` does not mean the image cannot be embedded, only that it has not been yet.


#### Examples

> https://api.harvardartmuseums.org/image/465905  
> Returns the full record for image 465905 which depicts the object "Untitled [with Anna May Wong]”.  

#### Response

```json
{
    "id": 465905,
    "imageid": 465905,
    "fileid": 4997146,
    "caption": null,
    "alttext": null,
    "description": null,
    "copyright": "President and Fellows of Harvard College",
    "baseimageurl": "https://nrs.harvard.edu/urn-3:HUAM:760994",
    "renditionnumber": "760994",
    "date": "2016-08-04",
    "height": 2550,
    "width": 1955,
    "accesslevel": 1,
    "format": "image/jpeg",
    "technique": "Make:Hasselblad;Model:Hasselblad H5D-50c MS;Orientation:1;Software:Adobe Photoshop CS6 (Macintosh);",
    "lastupdate": "2020-07-17T06:30:34-0400"
  }
```

## Get similar images

`GET /image/IMAGE_ID/similar` will get images that resemble the specified image.

Four signals are returned, each as its own array. An image that lacks the source data for a signal returns an empty array for it.

| Signal | Description |
| :--------- | :----- |
| visual | Images that look alike, compared image to image |
| semantic | Images whose descriptions convey similar content |
| perceptual | Images that are near-copies, compared pixel to pixel |
| color | Images with a similar distribution of color |

`visual` and `perceptual` both compare the picture, but not in the same way. `perceptual` is a hash, so it finds near-copies: crops, rotations, alternate renditions of the same photograph. `visual` compares a learned embedding, so it finds images that depict similar things even when no two pixels match. Two different paintings of a seated figure score far apart on `perceptual` and close on `visual`.

`visual` is only returned for images that have been through image embedding. An empty `visual` array does not mean no similar images exist.

**AI-assisted, but only in part.** `semantic` is model-derived and reads descriptions that are themselves often machine-written. `visual` is model-derived too: it compares vectors produced by an image embedding model. `perceptual` and `color` are computed from the pixels with no model involved. All four signals are always returned, so if you want nothing model-derived, read `perceptual` and `color` and ignore `semantic` and `visual`. See the [AI section](https://github.com/harvardartmuseums/api-docs/blob/master/sections/ai.md).

Include one or more of the following parameters.

| Parameter | Value |
| :--------- | :----- |
| apikey | YOUR API KEY ***required*** |
| size | 0-9+; the number of records returned per signal; default is 10, maximum is 100 |
| fields | comma separated list of data fields you want in the output |

Each record carries a `_score` showing how strong the match is. Scores are comparable within a signal but not across signals. Note that this response has no `info` block and no `records` wrapper.

Use `perceptual` to find duplicate or near-duplicate photography of the same work, and `semantic` to find images of different works that depict similar things.

#### Examples

> https://api.harvardartmuseums.org/image/56/similar  
> Returns images similar to image 56.  
>   
> https://api.harvardartmuseums.org/image/56/similar?size=5&fields=imageid,baseimageurl  
> Returns five images per signal with only the image ID and base URL.  

#### Response

```json
{
    "semantic": [
        {
            "id": 286626,
            "imageid": 286626,
            "caption": null,
            "alttext": null,
            "description": null,
            "baseimageurl": "https://nrs.harvard.edu/urn-3:HUAM:INV173416_dynmc",
            "height": 197,
            "width": 1024,
            "accesslevel": 1,
            "format": "image/jpeg",
            "_score": 0.8751681
        }
    ],
    "perceptual": [],
    "color": []
}
```
