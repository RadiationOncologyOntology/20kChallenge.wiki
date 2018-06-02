This page describes the data model and associated artifacts to be used in the 20kChallenge project

What is being delivered
* A project specific data model in TTL
* A visualization of the project specific data model 
* A mapping file for D2RQ for a CSV sample data file

## Prerequisites
* JDBC driver for csv: ([csvjdbc](http://csvjdbc.sourceforge.net/))
* Database to RDF mapping engine ([D2RQ](http://d2rq.org/))
* JDBC driver for csv jar included in the lib\db-drivers folder of D2RQ

## 1. Information model
_For patients with non-small-cell-lung-cancer:_
* _T stage[1,2,3,4]_ 
* _N Stage[0,1,2,3]_ 
* _M Stage[0,1]_ 
* _Date of Diagnosis[e.g."2012-01-25"]_
* _Survival at two years[true or false]_

## 2. Data Model visualization
* Go to http://sparql.cancerdata.org/ld-vowl 
* Fill in your endpoint (e.g. http://sparql.cancerdata.org/namespace/challenge20k/sparql)
* Click visualize
* In settings 
   * make sure you have number of classes at 100 (or more) 
   * include http://www.w3.org/2002/07/owl#NamedIndividual as a blacklisted Class (otherwise these will dominate in the visualization) 
* include http://www.w3.org/2002/07/owl#Axiom as a blacklisted Class
* Click stop, reload and check your data model
Something like the picture below should appear
![](images/challenge20k.PNG)

[sample data](files/20kChallenge_data.csv).

## 3. D2RQ mapping 
* Using the VOWL visualization make a mapping file. Example can be found here: [sample mapping](https://raw.githubusercontent.com/wiki/RadiationOncologyOntology/ROO/files/mapping.ttl)
* Dump the triples using D2RQ as Turtle (e.g. dump-rdf -o data.ttl -f TURTLE mapping.ttl) and upload to the SPARQL endpoint. An example results can be found here: [target triples](https://raw.githubusercontent.com/wiki/RadiationOncologyOntology/ROO/files/data.ttl).
* Re-visualize and check (step 4) the data model with LD-VOWL

## 4. Artifacts 
* OWL: A project specific data model in OWL
* LD-VOWL: A visualization of the project specific data model for non OWL experts
* D2RQ, CSV and TURTLE: Source data, mapping, target triples 



