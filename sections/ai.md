# AI

Parts of this API are made by machines. This section says which parts, what made them, how to tell machine-made data apart from the rest, and how to work without it if you would rather not use it.

Six features involve AI.

| Feature | What the model does | Where it appears |
| :--------- | :----- | :----- |
| Annotations | Tags, categorizes, captions, and describes our images, and detects faces and text in them | the [annotation](annotation.md) resource |
| Descriptions | Writes prose about an image | `descriptions`  on [image](image.md) records |
| Summaries | Writes prose about a work from its images and our own descriptive text | `summaries`  on [object](object.md) records |
| Discovery hooks | Writes short, expressive phrases about a work from its image descriptions | `discoveryhooks` on [object](object.md) records |
| Semantic search | Matches your query to records by meaning rather than by words | the `semantic` parameter, documented in the [search](search.md) section |
| Similarity signals | Finds records that resemble one another | `GET /object/OBJECT_ID/similar` and `GET /image/IMAGE_ID/similar` |

Everything else is either made by people or computed by ordinary deterministic code. The colors attached to objects and images are read pixel by pixel, not modeled. Aggregations and facets are counts. The [color](color.md) and [spectrum](spectrum.md) vocabularies and the structured curatorial fields come from our staff and our collections management system.

## What we use AI for

We use external commercial services to perform face detection, text detection, tagging, categorization, and captioning on our images, and to write short descriptions of the works in the collections. We do not use custom training sets with these services. We feed in our images and data as-is. We then process, store, and serve whatever comes out.

We are paying customers of these services. We do not have partnerships with them, nor do we endorse any one in particular. All of the services are black boxes so we use them and provide the data, in part, to call attention to the differences and biases inherent in AI services.

**None of it is reviewed record by record.** There is far too much of it for that. Treat machine-made data as an aid to discovery, not a curatorial statement: it is a plausible guess about what an image contains, not a claim the museum is making about the work.

## The services we use

- [Amazon Nova](https://aws.amazon.com/ai/generative-ai/nova/)
- [Amazon Rekognition](https://aws.amazon.com/rekognition/)
- [Anthropic Claude on AWS Bedrock](https://aws.amazon.com/bedrock/claude/)
- [OpenAI on Azure](https://azure.microsoft.com/en-us/products/ai-services/openai-service)
- [Clarifai](https://clarifai.com/)
- [Cohere on AWS Bedrock](https://aws.amazon.com/bedrock/cohere/)
- [Google Gemini](https://cloud.google.com/ai/gemini/)
- [Google Vision](https://cloud.google.com/vision/)
- [Imagga](https://imagga.com/)
- [Meta Llama on AWS Bedrock](https://aws.amazon.com/bedrock/llama/)
- [Microsoft Cognitive Services](https://www.microsoft.com/cognitive-services)
- [Mistral Pixtral on AWS Bedrock](https://aws.amazon.com/bedrock/mistral/)
- [Moonshot AI on AWS Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-moonshot-ai.html)
- [Qwen on Hyperbolic/AWS Bedrock](https://qwenlm.github.io/)
- [Writer on AWS Bedrock](https://aws.amazon.com/bedrock/writer/)

This is the list for the whole API. We change services and models as they come and go, so rather than reading a service name here and assuming it produced a given record, read the record's own provenance fields. The next section says which ones those are.

## Where AI shows up

| Resource | What is machine-made | How to tell |
| :--------- | :----- | :----- |
| [object](object.md) | `summaries` and `discoveryhooks`; the `semantic` parameter; all five signals of `GET /object/OBJECT_ID/similar` | `method` and `author` on each summary, `method` and `model` on each discoveryhook, `service` and `model` on `embeddings.image` |
| [image](image.md) | entries in `descriptions`; the `semantic` parameter; the `visual` and `semantic` signals of `GET /image/IMAGE_ID/similar` | `method` and `author` on each description, `service` and `model` on `embedding` |
| [annotation](annotation.md) | most of the resource | `source` and `model` on every record |
| [exhibition](exhibition.md), [publication](publication.md) | the `semantic` parameter, which reads AI-written image descriptions along with the human text | nothing in the record; the ranking is what is affected |
| [gallery](gallery.md), [video](video.md), [audio](audio.md) | the `semantic` parameter, which reads human-written text | nothing in the record; the ranking is what is affected |

## Telling the difference, record by record

Where a record can report its own provenance, it does. Read these fields rather than relying on this page staying current.

**source** on an annotation describes how it was generated  
Every value except `Manual` means the annotation came from machine processing. The full list is in the [annotation section](https://github.com/harvardartmuseums/api-docs/blob/master/sections/annotation.md).

**model** on an annotation names the specific model, where one was recorded  

**confidence** on an annotation is the service's reported confidence, from 0 to 1  
A value of -1 means the service did not provide one. It is the service grading its own work, so treat it as a hint rather than as a measurement. It cannot be measured or compared across services.

**method** and **author** on an entry in `summaries` or `descriptions` record how that text was produced and who produced it, a person or a model  
`discoveryhooks` are always machine-written, so they carry **model** in place of **author**.

**raw** on an annotation is the unparsed response from the service  

Add `highlight=1` to any search and each record gains a `_highlight` block naming the fields your query matched, so you can see when a result was found through machine-written text.

## Working without AI

Everything in this table works today.

| Instead of | Use |
| :--------- | :----- |
| the `semantic` parameter | `keyword`, or `q` for a field-scoped query, or `exact_title` for an exact lookup |
| `GET /object/OBJECT_ID/similar` | `relatedto`, which finds objects curatorially related to the one you name |
| the `visual` and `semantic` signals of `GET /image/IMAGE_ID/similar` | the `perceptual` and `color` signals, which compare images pixel by pixel with no model involved |
| machine-made annotations | `source=Manual` |
| `summaries` and `discoveryhooks` | a `fields` list that leaves them out, or `view=minimal`, `view=core`, or `view=stats`, none of which include them |

> https://api.harvardartmuseums.org/annotation?source=Manual  
> Returns only the annotations made by people.  
>   
> https://api.harvardartmuseums.org/object?relatedto=299843  
> Finds objects curatorially related to a work, with no model involved.  
>   
> https://api.harvardartmuseums.org/object/299843?view=core  
> Returns a citation-style record that carries no summaries or discovery hooks.  

Two things to know before you rely on that table.

**On the image resource, `keyword` is not AI-free.** It searches the machine-written descriptions along with the human ones, and nearly every image has a machine-written description, so this is the common case rather than an edge case. If you need a lexical search over human text alone, use `q` scoped to the field you want.

**`GET /image/IMAGE_ID/similar` always returns all four signals.** There is no parameter for asking for a subset, so read `perceptual` and `color` and ignore `visual` and `semantic`.

#### Things to know

* Annotations are never embedded in object or image records. They live only on the annotation resource, so they cost you nothing unless you ask for them.
* The similarity endpoints are separate endpoints. An ordinary object or image request never returns them.
* `semantic` is opt-in. On a resource that does not support it the request runs as though you had not supplied it.
* Supplying `semantic` alongside `keyword` or `q` runs a hybrid search, so part of the fused ranking is model-derived even though your keyword query is not.
* The [info](info.md) resource reports this machine-readably. An endpoint with `semantic` in its `filters` array accepts semantic search, and one with a non-empty `similar` block has a similarity endpoint.
