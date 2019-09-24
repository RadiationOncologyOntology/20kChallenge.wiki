Welcome to the 20kChallenge wiki!  

***

This wiki accompanies the manuscript  
'Distributed learning on 20 000+ lung cancer patients - The Personal Health Train'  
by  
__T.M. Deist__, __F.J.W.M. Dankers__, P. Ojha, S.M. Marshall, T. Janssen, C. Faivre-Finn, C. Masciocchi, V. Valentini, J. Wang, J. Chen, Z. Zhang, E. Spezi, M. Button, J.J. Nuyttens, R. Vernhout, J. van Soest, A. Jochems, R. Monshouwer, J. Bussink, _G. Price_, _P. Lambin_, _A. Dekker_  
(Bolded and italicized authors contributed equally)

***

The 20k challenge aims to perform distributed learning in more than 20.000 patients.

Participating institutes collect anonymized data in csv files. In each institute, this data is transformed to RDF triples  using public ontologies which enhances the data with metadata. The RDF triples are then stored in a local Blazegraph endpoint. 
Machine learning algorithms are deployed at participating hospitals via the Varian Learning Portal (VLP). The VLP sends these algorithms to the Varian Learning Connector which is installed at each participating institute. With permission from the institutes, the algorithms then learn from the data available in the local Blazegraph endpoint. No individual patient data leaves its institute.

The input data format is described [here](https://github.com/RadiationOncologyOntology/20kChallenge/wiki/Input-data-format).  
A short tutorial for transforming data (following the prescribed input data format) into RDF triples is available [here](https://github.com/RadiationOncologyOntology/20kChallenge/wiki/Tutorial).  
The MATLAB code used to deploy the machine learning algorithms via the VLP is available [here](https://github.com/RadiationOncologyOntology/20kChallenge).


