This page describes the required format of the input data used in the 20k Challenge. Exemplary data is available: [20kChallenge_data.csv](https://github.com/RadiationOncologyOntology/20kChallenge/wiki/files/20kChallenge_data.csv). Data from participating institutes follow the same format. 

The first line of the csv file contains the following headers:  
`id,t,n,m,stage,date_of_diagnosis,date_of_fu,vital_status`

The permitted labels are:
* ID [local anonymized ID]
* T stage [Tx, Tis, T0, T1, T1mi, T1a, T1b, T1c, T2, T2a, T2b, T3, T4]
* N Stage [Nx, N0, N1, N2, N3]
* M Stage [Mx, M0, M1, M1a, M1b, M1c]
* Overall Stage [0, Occult, I, IA, IA1, IA2, IA3, IB, II, IIA, IIB, III, IIIA, IIIB, IIIC, IV, IVA, IVB]
* Date of Diagnosis [e.g."2012-01-25"]
* Date of Follow-up or Death [e.g."2016-01-25"], this is the data of last follow-up of an alive patient or the date of death of a deceased person
* Vital status at follow-up [dead, alive]
### Example 
```
id,t,n,m,stage,date_of_diagnosis,date_of_fu,vital_status
1,T1,N0,M0,I,2012-01-01,2015-01-01,dead
2,T2,N1,M1,IA,2013-03-05,2015-01-01,dead
3,T3,N2,M0,IB,2014-04-16,2018-01-01,alive
```
Inclusion criterion: non-small cell lung cancer (NSCLC)
None of the data elements are mandatory except the inclusion criterion.
