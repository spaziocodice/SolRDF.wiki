The SolRDF solrconfig.xml [1] contains a lot of extensions on top of the built-in Solr components and modules. Although most of them are described in this guide, in a dedicated section, this page offers an overview about how they are arranged in the main Solr configuration file and what their role is.    

For all things / attributes / parameters / sections not covered here and generally related with Solr configuration you can refer to the Solr Wiki [2].     
Being a regula Solr configuration file, you can change, tune and adjust each aspect of Solr behaviour, in terms of search and indexing. However, keep in mind that something (explicitly described in this guide) cannot be changed, otherwise the "RDF" perspective will stop working.    

# HTTPServletRequest
When Solr receives an incoming request, it creates a kind of context, which is actually a Map<Object,Object> that carries on several attributes collected through the execution chain.       
By default the HTTP request representation (i.e. the javax.servlet.http.HttpServletRequest instance) is not inserted in such context. SolRDF requires that for several reasons (e.g. HTTP Headers): that's the reason you'll find the following fragment in solrconfig.xml:    
```xml
<requestParsers 
   enableRemoteStreaming="true" 
   multipartUploadLimitInKB="2048000" 
   formdataUploadLimitInKB="2048" 
   addHttpRequestToContext="true"/>
```
The _addHttpRequestToContext_ in the snippet above, which is absent (i.e. false) in a default Solr installation, causes the _HttpServletRequest_ to be inserted in the Solr (Request) Context. Later, it can be retrieved using the "httpRequest" key:

```Java
// request is an instance of SolrQueryRequest
Map<Object,Object> context = request.getContext();
HttpServletRequest httpRequest = (HttpServletRequest) context.get("httpRequest");
String accept = httpRequest.getHeader(HttpHeaders.ACCEPT);
```
(Continue)    

-------------------------------------------
[1] https://github.com/agazzarini/SolRDF/blob/master/solrdf/src/solr-home/store/conf/solrconfig.xml  
[2] https://wiki.apache.org/solr/SolrConfigXml
 