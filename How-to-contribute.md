If you are interested in the OSIRIS data framework and you want to contribute and develop new extensions or simply update existing concepts, you are more than welcome. You just have to read the following procedure.

1. Fork the OSIRIS project and clone it on your local repository.

2. Have a look to the [OSIRIS physical model schema](https://github.com/siric-osiris/OSIRIS/blob/master/documentation/MPD_OSIRIS_model_v1.1.05.png) and check if the concept (or an attribute of a concept) you want to add doesn't already exist. If not, you can start suggesting OSIRIS model extensions!

3. Edit **the Data Element Concept** file (data/DataElementConcept.tsv) in your local repository, add/update any information : 
  * _ObjectClass_ : the name of the concept to add/update
  * _ObjectProperty_ : the name of a property/attribute to add/update
  * _DataElementConcept_ : the Data Element Concept key which MUST be the concatenation of the _ObjectClass_ value and the _ObjectProperty_ value separated by an underscore ("_")
  * _ObjectPropertyLabelEN_ : the english label of the property
  * _ObjectPropertyLabelFR_ : the french label of the property
  * _ConceptualDomain_ : if your property is using a value set, please indicate here the name of the value set. The name of the value set MUST be the same as the one used in the field _ConceptualDomain_ in the **Conceptual Domain** file.
  * _FormatConceptualDomain_ : the format of  the property value (String, Integer, Float, Date)
  * _Required_ : indicate if the property is _optional_ or _mandatory_ (if the property is mandatory with conditions, please detail the rule)
  * _DataElementConceptDefFR_ : the french description of the Data Element Concept
  * _DataElementConceptDefEN_ : the english description of the Data Element Concept
  * _IdDataElementConcept_ : if you're adding a new Data Element Concept, please add **NEW** in this field, otherwise leave it as it is.
  * _Examples_ : please, give some examples of possible values for the property

If the concepts or the properties that you are adding require the use of value sets, you have to complete the **Conceptual Domain** file and add the corresponding value sets. We **DON'T RECOMMEND TO UPDATE THE EXISTING VALUE SETS** but you can suggest any modifications by declaring Github issues [here](https://github.com/siric-osiris/OSIRIS/issues).

4. Edit **the Conceptual Domain** file (data/ConceptualDomain.tsv) in your local repository, add any information :
  * _ValueMeaning_ : the value code in the value set
  * _LabelValueMeaning_ : the value label in the value set
  * _Referentiel_ : the reference of the terminology
  * _url_ : the resource URL of the terminology (if it exists)
  * _TypeConceptualDomain_ : the default value is _Enumerated_
  * _FormatConceptualDomain_ : the general format of the values (String, Integer, Float, etc.)
  * _ConceptualDomain_ : the name of the value set. The name of the value set MUST be the same at the one used in the field _ConceptualDomain_ in the **Data Element Concept** file.

For data integration purpose, we have defined specific flat files (called "pivot" files). There is one file by existing concept (Patient, TumorPathologyEvent, BiologicalSample, etc.). Each file is named using the following naming system *OSIRIS_pivot_&lt;ObjectClass&gt;.csv*

5. If you want to update existing pivot files, edit the corresponding file and add or update fields.
6. If you want to create a new pivot file for adding a new concept, add another pivot file in the [pivot/ directory](https://github.com/siric-osiris/OSIRIS/tree/master/pivot) of your local repository. Please comply with the naming system described above.

Last steps, you are almost done...

7. Commit and push your modifications on your Github fork
8. If you want to contribute and make your updates available in the official OSIRIS release, please make a Github pull request.

The OSIRIS group will assess your request, check its relevance and control if there is no conflict with the current OSIRIS model. If your request is granted, your contribution will be added to the official OSIRIS model and the OSIRIS physical model will be updated by the OSIRIS group.

For any question or support, please contact us at contact@siric-osiris.fr