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

