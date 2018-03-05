The full model-relational mappings of the MG meta-model (https://github.com/DECENTSoftwareAssessment/DECENT.Meta/blob/master/model/MG.ecore) to a relational database. An initial mappings can be generated automatically with Hibernate/Teneo and customised further to account for certain details such as column and table names in the database that may be different from the meta-class and property
names defined in the meta-model. The default mapping is available at https://github.com/DECENTSoftwareAssessment/DECENT.ResourceTools/blob/master/mapping/mg.hbm.xml.

In addition, a partial mapping leaving out certain concepts and characteristics can be defined, in case the sensitive information such as the content and patches needs to be left out. One such partial mapping which has been used in the realisation of the model-based software mining infrastructure is included in https://github.com/DECENTSoftwareAssessment/DECENT.ResourceTools/blob/master/mapping/mg-no-content-lineblame-patch.hbm.xml.

Further mappings including different subsets are also available under https://github.com/DECENTSoftwareAssessment/DECENT.ResourceTools/tree/master/mapping.
