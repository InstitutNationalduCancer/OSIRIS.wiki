If you are interested in the OSIRIS data framework and you want to contribute and develop new extensions or simply update existing concepts, you are more than welcome. You just have to read the following procedure.

1. Fork the OSIRIS project and clone it on your local repository.

2. Have a look to the [OSIRIS physical model schema](https://github.com/siric-osiris/OSIRIS/blob/master/documentation/MPD_OSIRIS_model_v1.1.05.png) and check if the concept (or an attribute of a concept) you want to add doesn't already exist. If not, you can start suggesting OSIRIS model extensions!

3. Edit **the Data Element Concept** file (data/DataElementConcept.tsv), add/update any information : 
  * _ObjectClass_ : the name of the concept to add/update
  * _ObjectProperty_ : the name of a property/attribute to add/update
  * _DataElementConcept_ : the Data Element Concept key which MUST be the concatenation of the _ObjectClass_ value and the _ObjectProperty_ value separated by an underscore ("_")
  * _ObjectPropertyLabelEN_ : the english label of the property
  * _ObjectPropertyLabelFR_ : the french label of the property
  * _ConceptualDomain_ : if your property is using a value set, please indicate the name of the value set. The name of the value set MUST be the same at the one used in the field _ConceptualDomain_ in the /data/ConceptualDomain.tsv file.
  * _FormatConceptualDomain_
  * _Required_
  * _DataElementConceptDefFR_
  * _DataElementConceptDefEN_
  * _IdDataElementConcept_
  * _Examples_
