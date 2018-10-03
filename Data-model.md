This page describes the data model and associated artifacts to be used in the 20kChallenge project

## Information model
The 20k challenge will learn a model from the data elements listed below

Elements
* T stage [Tx, Tis, T0, T1, T1mi, T1a, T1b, T1c, T2, T2a, T2b, T3, T4]
* N Stage [Nx, N0, N1, N2, N3]
* M Stage [Mx, M0, M1, M1a, M1b, M1c]
* Overall Stage [0, Occult, I, IA, IA1, IA2, IA3, IB, II, IIA, IIB, III, IIIA, IIIB, IIIC, IV, IVA, IVB]
* Date of Diagnosis [e.g."2012-01-25"]
* Date of Follow-up or Death [e.g."2016-01-25"], this is the data of last follow-up of an alive patient or the date of death of a deceased person
* Vital status at follow-up [dead, alive]

Inclusion: Non-small-cell-lung-cancer

Non of the data elements are mandatory except the inclusion criteria.

## Artifacts
* Data model: [20kChallenge_datamodel.ttl](files/20kChallenge_datamodel.ttl)
* Sample data in csv: [20kChallenge_data.csv](files/20kChallenge_data.csv)
* Mapping file for D2RQ and the csv file: [20kChallenge_mapping.ttl](files/20kChallenge_mapping.ttl)
* Sample data mapped in ttl: [20kChallenge_data.ttl](files/20kChallenge_data.ttl)
* SPARQL query to retrieve data in a matrix: [20kChallenge_query.sparql](files/20kChallenge_query.sparql)
* SPARQL query to statistics on the data : [20kChallenge_statistics.sparql](files/20kChallenge_statistics.sparql)

## Data Model visualization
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

## Prerequisites to convert csv to triples
* JDBC driver for csv: ([csvjdbc](http://csvjdbc.sourceforge.net/))
* Database to RDF mapping engine ([D2RQ](http://d2rq.org/))
* JDBC driver for csv jar included in the lib\db-drivers folder of D2RQ
* RDF store 

## Convert csv to triples 
* Put the csv [20kChallenge_data.csv](files/20kChallenge_data.csv) on your local system
* Modify the mapping file ([20kChallenge_mapping.ttl](files/20kChallenge_mapping.ttl)) with the right folder where the csv is located. 
* Dump the triples using D2RQ as Turtle (e.g. dump-rdf -o 20kChallenge_data.ttl -f TURTLE 20kChallenge_mapping.ttl) and upload 20kChallenge_data.ttl to your RDF store. 
* Validate the result with the following SPARQL query: [20kChallenge.sparql](files/20kChallenge.sparql). You need to upload the latest ROO version to your RDF store for this to work (v0.5 on https://bioportal.bioontology.org/ontologies/ROO)

## Convert database to triples 
* Modify the mapping file ([20kChallenge_mapping.ttl](files/20kChallenge_mapping.ttl)) with the database connection and your column names. 



