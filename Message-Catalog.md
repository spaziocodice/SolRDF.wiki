Each message produced by SolRDF has the following format :   

`<DATE> <PRIORITY> <MESSAGE-ID> : <MESSAGE> `  

Where :     

* DATE is the date and time at which the message was added  
* PRIORITY is the priority level. Could be one of the following : DEBUG, WARN, INFO, ERROR, FATAL 
* MESSAGE-ID if : is the message unique identifier (e.g. SOLRDF-000086)
* MESSAGE is the log message  
   
For example    

`2014-01-15 17:05:42,105 DEBUG <SOLRDF-00090> : Switching to Hybrid mode.`  

The following table lists the whole message catalog. Being SolRDF a work in progress, this catalog is frequently updated.     

CODE|LEVEL|MESSAGE|DESCRIPTION / ACTION    
|---|---|----|--------|    
|00086|E|_Detected invalid facet ranges (low bound: %s, high bound: %s)_|The request contains invalid facet range query bounds (start and / or end). Check the _facet.range.start_ and _facet.range.end_ parameters.  See [Range Faceting](https://github.com/agazzarini/SolRDF/wiki/Faceted%20search#facet-objects-ranges-queries) for more information.|