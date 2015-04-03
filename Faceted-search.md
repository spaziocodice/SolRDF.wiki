_"Faceted search, also called faceted navigation or faceted browsing, is a technique for accessing information organized according to a faceted classification system, allowing users to explore a collection of information by applying multiple filters.   
A faceted classification system classifies each information element along multiple explicit dimensions, called facets, enabling the classifications to be accessed and ordered in multiple ways rather than in a single, pre-determined, taxonomic order."_      
_(Source: Wikipedia)_

Apache Solr built-in faceting capabilities are nicely described in the official Solr Reference Guide [1] or in the Solr Wiki [2].       
In SolRDF, due to the nature of the underlying data, faceted search assumes a shape which is a bit different from traditional faceting over structured data. For instance, while in a traditional Solr schema we could have something like this:
```xml
<field name="title" .../>
<field name="author" .../>
<field name="publisher" .../>
<field name="publication_year" .../>
<field name="isbn" .../>
<field name="subject" .../>
...
```
In SolRDF data is always represented as a sequence of triples, that is, a set of assertions (aka statements),  representing the state of a given entity by means of three / four compounding members: a **s**ubject, a **p**redicate, an **o**bject and an optional **c**ontext. 
The holding schema, which is described better in a [dedicated section](Schema) of this Wiki, is, simplifying, something like this:    
```xml
<!-- Subject -->
<field name="s" .../>

<!-- Predicate -->
<field name="p" .../>

<!-- Object -->
<field name="o" .../>
```
A "book" entity would be represented in the following way:
```
<#xyz>
    dc:title "La Divina Commedia" ;   
    dc:creator "Dante Alighieri" ;
    dc:publisher "ABCD Publishing";
    ...
```
A faceted search makes sense only when the target aggregation field or criteria leads to a literal value, a number, something that can be aggregated and classified. That's the reason you will see, in a traditional Solr schema that indexes books, a request like this:
```
&facet=true&facet.field=year&facet.field=subject&facet.field=author 
```
In the example above, we are requesting facets for three fields: year, subject and author. In SolRDF we don't have such "dedicated" fields like year or author, but we always have s,p,o and an optional c.   
Faceting on s, p and c, although perfectly possible using plain Solr facet fields (e.g. facet.field=s&facet.field=p), doesn't make much sense because they are always URI or blank nodes. Instead, the field where faceting reveals its power is the object (o). But again, asking for plain faceting on "o" field (i.e. facet.field=o), will result in a facet that aggregates apples and bananas: each object represents a different meaning, it could have a different domain and data-type.  We need a way to identify a given range of objects.      
In RDF, what determines the range of the object of a given triple, is the second member, the predicate. So instead of indicating what is the target field of a given facet, we will indicate a query that selects a given range of objects values. An example will be surely more clear.

Solr (field) faceting:
```
&facet=true&facet.field=author
```
SolRDF (field) faceting:
```
&facet=true&facet.field.q=p:<http://purl.org/dc/elements/1.1/creator>
```   
The query will select all objects having an author as value, and then faceting will use those values. The same concept can be applied to range faceting. That's the reason some concept on Solr faceting have a corresponding counterpart in SolRDF, as illustrated in the following table:   

| Solr | SolRDF|   
|----|----|    
|Facet fields|Facet fields queries (although plain facet fields are supported) |   
|Facet ranges|Facet ranges queries|      
    
The next sections will describe and detail the several kinds of faceting capabilities of SolRDF.    
    
[1] https://cwiki.apache.org/confluence/display/solr/Faceting   
[2] https://wiki.apache.org/solr/SolrFacetingOverview 