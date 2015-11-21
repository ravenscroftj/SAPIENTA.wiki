# Training SAPIENTA #

This guide should explain how to retrain the SAPIENTA pipeline using a new set of documents.

##Use cases##

### Retrain model for a different topic domain (i.e. from biomedical to computer science)###

#### You will need ####

* [Installed SAPIENTA instance](https://bitbucket.org/partridge/sapienta/src/aad925189342fb6f17896c9f6846749d4ace977a/install.md?at=master&fileviewer=file-view-default)
* A running instance of CANDC tools server running on default port (9004)
* A set of SciXML or Pubmed DTD papers with CoreSC annotations that you wish to train on.

#### This process will produce ####

* An 'ngrams' model file which filters out ngrams deemed unimportant in the model which are not filtered out via the British National Collection (BNC) stopwords list.
* A predictive model for CoreSC classification of sentences.






### Adapt SAPIENTA to use a different machine learning algorithm ###

TODO