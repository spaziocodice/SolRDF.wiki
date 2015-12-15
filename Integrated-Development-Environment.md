# Setting up the project 
Setting up a Development Environment for SolRDF is quite easy. The instructions here are specific for Eclipse but they can be easily translated to other IDEs. 

I assume you have installed

* JDK 8   
* a recent version of Eclipse, which comes with everything you need for working with SolRDF codebase
* in case you have an old version of _Eclipse_, you need _m2e_ and _eGit_ or similar plugins 

First, if you want or plan to contribute, you should fork this project as a local repository in your GitHub account, otherwise you can simply clone this repository (using command line or eGit perspective facilities) 

Once you have the project / repository locally, go to the Java perspective, right click in the project / package explorer and choose 

_Import >> Maven >> Existing Maven Projects_   

At the end (probably the very first time there's a bit to wait, Maven will download the required dependencies) you will see three projects in the workspace:

* **solrdf**: the top level project, which acts as a container for the others 
* **solrdf-core**: this is SolRDF
* **solrdf-client**: the SolRDF (Java) client library
* **solrdf-integration-tests**: as the name suggests, this project contains integration tests.

Under the folder 

_solrdf/src/dev/eclipse_

you can find some useful Eclipse launcher configurations:

* build-test-and-install.launch
* install-without-tests.launch

Just right click on one of them and choose 

_Run as >> ..._

The test suite (or a test case) can be also run using 

_Run / Debug as >> JUnit test_

# How to debug SolRDF

Starting version 5.x (the current version used by SolRDF) Solr is no longer distributed as a .war file. That means it's not possible to run it using things like Cargo. A quick way to work with SolRDF is 

* Create a class which extends org.gazzax.labs.solrdf.integration.IntegrationTestSupertypeLayer 
* Create a test method 
* Put some breakpoints within that method or using a dummy Thread.sleep(10000000L)

```Java
public class MyIntegrationTest extends IntegrationTestSupertypeLayer {
    @Test
    public void foo() throws Exception {
         Thread.sleep(10000000000L);
    } 
}   
```  
Then, right click on that class and select 

_Debug as >> JUnit Test_

As part of the test execution Solr will be (downloaded and) started. You should see something like this in the console:

```
13:37:03,244 INFO  Looking for old index directories to cleanup for core store in /tmp/.../store/data/
13:37:03,340 INFO  no updateRequestProcessorChain defined as default, creating implicit default
13:37:03,381 INFO  Using default statsCache cache: org.apache.solr.search.stats.LocalStatsCache
13:37:03,394 INFO  Hard AutoCommit: if uncommited for 15000ms;
...
13:37:03,396 INFO  newest commit generation = 1
13:37:03,422 INFO  [store] Registered new searcher Searcher@4b6c3178[store] 
```
At this point SolRDF is running in debug mode, so that means you can index, search and put some breakpoints somewhere (in SolRDF or in Solr classes)  

# How to contribute
Follow the procedure described in this page on top of a forked repository; then, once your changes are ready, create a PullRequest and follow the procedure. 