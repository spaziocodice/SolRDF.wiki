_"Faceted search, also called faceted navigation or faceted browsing, is a technique for accessing information organized according to a faceted classification system, allowing users to explore a collection of information by applying multiple filters."_      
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
```Java
facet=true
&facet.field=year
&facet.field=subject
&facet.field=author 
```
In the example above, we are requesting facets for three fields: year, subject and author. In SolRDF we don't have such "dedicated" fields like year or author, but we always have s,p,o and an optional c.   
Faceting on s, p and c, although perfectly possible using plain Solr facet fields (e.g. facet.field=s&facet.field=p), doesn't make much sense because they are always URI or blank nodes. Instead, the field where faceting reveals its power is the object (o). But again, asking for plain faceting on "o" field (i.e. facet.field=o), will result in a facet that aggregates apples and bananas: each object represents a different meaning, it could have a different domain and data-type.  We need a way to identify a given range of objects.      
In RDF, what determines the range of the object of a given triple, is the second member, the predicate. So instead of indicating what is the target field of a given facet, we will indicate a query that selects a given range of objects values. An example will be surely more clear.

Solr (field) faceting:
```Java
facet=true
&facet.field=author
```
SolRDF (field) faceting:
```Java
facet=true
&facet.field.q=p:<http://purl.org/dc/elements/1.1/creator>
```   
The query will select all objects having an author as value, and then faceting will use those values. The same concept can be applied to range faceting.  
The following table illustrates a comparison between Solr and SolRDF faceting capabilities:

| Solr | SolRDF| Tracking issue |  
|----|----|---|    
|Facet Fields|Facet Fields| N.A.|   
|Facet Queries|| N.A.|
| |Facet Fields Queries|[#47](/agazzarini/SolRDF/issues/47) (Not yet committed in master)|   
|Facet Ranges|| N.A.|
||Facet Ranges Queries|[#28](/agazzarini/SolRDF/issues/28) (Not yet committed in master)|      
    
The next sections will describe and detail the several kinds of faceting capabilities of SolRDF.    

## Facet Fields   
Traditional field faceting is supported on SolRDF: you can have a field (remember: **s**,**p**,**o** or **c**) to be treated as a facet by means of the _facet.field_ parameter. All other parameters described in the Solr Reference Guide [1] are supported. Some examples:    

###### Example 1: field faceting on predicates with a minimum count of 1 
```java
q=SELECT * WHERE {?s ?p ?o}  
&rows=0  
&facet=true  
&facet.field=p  
&facet.mincount=1    
```
###### Example 2: field faceting on subjects and predicates with a different minimum count  
```java
q=SELECT * WHERE {?s ?p ?o}  
&rows=0  
&facet=true  
&facet.field=p  
&facet.field=s  
&f.s.facet.mincount=1  
&f.p.facet.mincount=10   
```
###### Example 2: field faceting on predicates with a prefix (Dublin Core namespace) and minimum count constraints 
```java
q=SELECT * WHERE {?s ?p ?o}
&rows=0  
&facet=true  
&facet.field=p  
&facet.prefix=<http://purl.org/dc/elements/1.1  
```
## Facet Objects Queries

> Please have a look at the progress status of this feature in issue [#47](/agazzarini/SolRDF/issues/47)

Facet field queries have basically the same meaning of facet fields: the only difference is that, instead on indicating a target field, faceting is always done on the **o**(bject) field, and you can indicate, with a query, which objects will be faceted. Some examples: 

###### Example 1: field faceting on publishers
```java
q=SELECT * WHERE {?s ?p ?o}
&rows=0  
&facet=true  
&facet.field.q=p:<http://purl.org/dc/elements/1.1/publisher>
&facet  
```
###### Example 2: field faceting on names (authors and contributors)

```java
q=SELECT * WHERE {?s ?p ?o}
&rows=0  
&facet=true  
&facet.field.q=p:<http://purl.org/dc/elements/1.1/creator> p:<http://purl.org/dc/elements/1.1/contributor>  
```
###### Example 3: field faceting on relations belonging to a given resource
```java
q=SELECT * WHERE {?s ?p ?o}
&rows=0  
&facet=true  
&facet.field.q=+s:<http://org.example#xyz> +p:<http://purl.org/dc/elements/1.1/relation>  
```

The _facet.field.q_ parameter can be repeated, but in this case you must supply an alias for each query. In this way SolRDF will use that alias as the name of the facet:

(TBD) 

## Facet Objects Ranges Queries
> Please have a look at the progress status of this feature in issue [#28](/agazzarini/SolRDF/issues/28)
TBD
    
[1] https://cwiki.apache.org/confluence/display/solr/Faceting   
[2] https://wiki.apache.org/solr/SolrFacetingOverview 