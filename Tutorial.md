This short tutorial describes how to transform the 20k Challenge example data from a csv format to RDF triples and upload to a local blazegraph endpoint. The image below displays a visualization of the data model used in this tutorial. The Varian Learning Connector (or a comparable distributed learning infrastructure) could then access the data from this local blazegraph endpoint. This tutorial is created for Windows machines with Firefox.

Other csv files with data can be processed in the same way if they closely follow the formatting requirements described [here](https://github.com/RadiationOncologyOntology/20kChallenge/wiki/Input-data-format). 

![Data model visualization](https://github.com/RadiationOncologyOntology/20kChallenge/wiki/images/mapping_violet.png)

### Required files

* Sample data in csv: [20kChallenge_data.csv](https://github.com/RadiationOncologyOntology/20kChallenge/wiki/files/20kChallenge_data.csv)
* D2RQ mapping file to convert csv data to RDF triples according to data model: [20kChallenge_mapping.ttl](https://github.com/RadiationOncologyOntology/20kChallenge/wiki/files/20kChallenge_mapping.ttl)
* Sample data mapped to RDF triples (generated in the tutorial, but given for comparison): [20kChallenge_data.ttl](https://github.com/RadiationOncologyOntology/20kChallenge/wiki/files/20kChallenge_data.ttl)
* SPARQL query to retrieve data: [20kChallenge_query.sparql](https://github.com/RadiationOncologyOntology/20kChallenge/wiki/files/20kChallenge_query.sparql)
* SPARQL query to compute statistics on the data: [20kChallenge_statistics.sparql](https://github.com/RadiationOncologyOntology/20kChallenge/wiki/files/20kChallenge_statistics.sparql)


### Installing D2RQ

1. Download d2rq-0.8.1.zip at [http://d2rq.org/](http://d2rq.org/)
1. Unzip on local machine, e.g., in C:\cat_installation\
1. Download the JDBC driver for csv (this is necessary for D2RQ to read data from csv files): http://csvjdbc.sourceforge.net/ 
1. Place the JDBC driver in C:\cat_installation\d2rq-0.8.1\lib\db-drivers\

### Installing Blazegraph

1. Download installer at https://www.blazegraph.com/download/
1. Generate folder, e.g., C:\cat_installation\blazegraph
1. Copy the blazegraph.jar to C:\cat_installation\blazegraph
1. Create a file named blazegraph.properties containing:
    ```
	com.bigdata.rwstore.RWStore.readBlobsAsync=false
    com.bigdata.journal.AbstractJournal.file=blazegraph.jnl

    # The persistence engine.  Use 'Disk' for the WORM or 'DiskRW' for the RWStore.
    com.bigdata.journal.AbstractJournal.bufferMode=DiskRW

    # Setup for the RWStore recycler rather than session protection.
    com.bigdata.service.AbstractTransactionService.minReleaseAge=1

    # Enable group commit. See http://wiki.blazegraph.com/wiki/index.php/GroupCommit
    com.bigdata.journal.Journal.groupCommit=false
    com.bigdata.btree.writeRetentionQueue.capacity=4000
    com.bigdata.btree.BTree.branchingFactor=128

    # 200M initial extent.
    com.bigdata.journal.AbstractJournal.initialExtent=209715200
    com.bigdata.journal.AbstractJournal.maximumExtent=209715200

    ## Setup for QUADS mode without the full text index.
    com.bigdata.rdf.sail.truthMaintenance=false
    com.bigdata.rdf.store.AbstractTripleStore.quads=true
    com.bigdata.rdf.store.AbstractTripleStore.statementIdentifiers=false
    com.bigdata.rdf.store.AbstractTripleStore.textIndex=false
    com.bigdata.rdf.store.AbstractTripleStore.axiomsClass=com.bigdata.rdf.axioms.NoAxioms

    # Bump up the branching factor for the lexicon indices on the default kb.
    com.bigdata.namespace.kb.lex.com.bigdata.btree.BTree.branchingFactor=400

    # Bump up the branching factor for the statement indices on the default kb.
    com.bigdata.namespace.kb.spo.com.bigdata.btree.BTree.branchingFactor=1024
    ```
1. Copy the file blazegraph.properties to C:\cat_installation\blazegraph
1. In C:\cat_installation\blazegraph, create a bat file (e.g., named run.bat) containing:  
`java -Xmx2g -Dbigdata.propertyFile=blazegraph.properties -jar blazegraph.jar`  
to start blazegraph with the given settings.

### Starting Blazegraph

1. Run run.bat whenever blazegraph stopped or the computer was rebooted.

### Creating Namespace in blazegraph
1. Go to Firefox and go to the address: localhost:9999 
1. Go to the tab _Namespaces_.
1. See subsection _Create Namespace_, enter the name '20kChallenge' (or any other name), choose the mode _triples_, press _Create namespace_.
1. Click _Use_ next to the newly created namespace.

### Creating \& running conversion script (csv to RDF triples)
1. Copy the example data file [20kChallenge_data.csv](https://github.com/RadiationOncologyOntology/20kChallenge/wiki/files/20kChallenge_data.csv) and the corresponding mapping file [20kChallenge_mapping.ttl](https://github.com/RadiationOncologyOntology/20kChallenge/wiki/files/20kChallenge_mapping.ttl) to your local system, e.g., in C:\cat_installation\triples_conversion 
1. Adjust line 27 in 20kChallenge_mapping.ttl to the path to the folder containing the 20kChallenge_data.csv.
1. Create a bat file containing:  
    ```
    SET "d2rLocation=C:\cat_installation\d2rq-0.8.1\"
    SET "baseResourceUrl=http://localhost/rdf/20kChallenge/"
    SET "dataFile=20kChallenge_data.nt"
    SET "mappingFile=20kChallenge_mapping.ttl"
    SET "currentFolder=C:\cat_installation\triples_conversion\"
    CD "%d2rLocation%"
    CALL dump-rdf.bat --verbose -b "%baseResourceUrl%" -o "%currentFolder%%dataFile%" -f N-TRIPLE "%currentFolder%%mappingFile%"
    CD "%currentFolder%"
    ```
1. Adjust _d2rLocation_ and _currentFolder_. If mapping file and csv are not in the same folder, adjust their paths.
1. Execute the bat file. The triples will be located in the file 20kChallenge_data.nt.

### Loading triples into Blazegraph endpoint
1. Go to Firefox and go to the address: localhost:9999
1. Go to the tab _Update_. 
1. If you wish to remove all existing triples before uploading new triples: type DROP ALL, choose type _SPARQL Update_, and click _Update_.
1. Copy & paste the RDF triples from the file 20kChallenge_data.nt into the text box or drag \& drop the file in the text box, choose type _RDF Data_, choose format _N-Triples_, and click _Update_
1. Upload the latest ROO version to your RDF store
    1. Download v0.5 on [https://bioportal.bioontology.org/ontologies/ROO](https://bioportal.bioontology.org/ontologies/ROO) (choose file type .owl).
    1. Drag \& drop into the text box in the tab _Update_ and press _Update_.
	
### Validating the correct mapping of the triples
1. Copy the SPARQL query [20kChallenge_query.sparql](https://raw.githubusercontent.com/wiki/RadiationOncologyOntology/20kChallenge/files/20kChallenge_query.sparql).
1. Paste it into the text box in the tab _Query_.
1. Press _Execute_.
1. Compare the displayed data to the data in [20kChallenge_data.csv](https://github.com/RadiationOncologyOntology/20kChallenge/wiki/files/20kChallenge_data.csv).

### Finding the SPARQL endpoint address
For the Varian Learning Connector (VLC) to access the blazegraph endpoint. The site administrator needs to enter the SPARQL endpoint address in the Varian Learning Portal (VLP).
1. Go to Firefox and go to the address: localhost:9999.
1. Go to the tab _Namespaces_.
1. Hover over _Service Description_ to see the endpoint address.
1. Copy the address of this link (e.g., by right-clicking).
1. If blazegraph is installed on a different machine than the VLC, replace localhost by the blazegraph machine’s IP address.
