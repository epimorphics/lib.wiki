# text search api proposal -- draft

`QueryShape` allows injection of text queries,
ie searches for text that may be based on non-SPARQL indexes.

### TextQuery

TextQuery objects specify the variable that they bind when
doing a search, the RDF property that corresponds to the
field being searched, and the search string. 

### `QueryShape.setTextQuery(TextQuery tq)`

Saves the text query `tq` in this `QueryShape`.
When the `QueryShape` is converted into a SPARQL
query, `tq` will be translated into appropriate
SPARQL implementing that query.

### `ListQueryBuilder.textQuery(TextQuery tq)`

ListQueryBuilders now support the setting of text
queries which apply to any generated query for
the list.

### `QueryShape` text transforms

The transformation from `TextQuery` to SPARQL is mediated by
a `Transform`. Two text transforms are available

    com.epimorphics.sparql.text.ByJenaText
    com.epimorphics.sparql.text.BySparql
   
The first translates into a use of the jena text API,
the second into SPARQL regex filters (for small datasets
and experiments only).

In code, transforms can be set on a `QueryShape` using

    queryShape.getTransforms().add(transform)

When applied from a SPAI2 API, a .conf will contain declarations
like: 

    search = com.epimorphics.sparql.text.ByJenaText
    apptransforms = com.epimorphics.simpleAPI.queryTransforms.AppTransforms
    apptransforms.include = $search








## RESTRICTIONS (to be considered). 

Only one search query is allowed. (In practice
doing multiple lucene text searches has lead to poor
performance in the past, this may no longer be true
in Jena 3.*.)

## ISSUE

Making sure in the implementation that we don't fetch
the p-value of any resource more than once.

## TODO 

How to specify alternative back ends. We should
have at least a text:query back end available. Is
it worth having any more eg one that just uses
regexps to show willing?
