# Training SAPIENTA #

This guide should explain how to retrain the SAPIENTA pipeline using a new set of documents.

##Use cases##

### Retrain model for a different topic domain (i.e. from biomedical to computer science)###

#### You will need ####

* [Installed SAPIENTA instance](https://bitbucket.org/partridge/sapienta/src/aad925189342fb6f17896c9f6846749d4ace977a/install.md?at=master&fileviewer=file-view-default)
* A running instance of CANDC tools server running on default port (9004)
* A set of SciXML or Pubmed DTD papers with CoreSC annotations that you wish to train on.
* An up to date version of the BNC stopwords list in your sapienta.cfg under the key SAPIENTA_STOPWORDS_LIST (this is written.num.o5 which should be in the dropbox or available to download from here).

#### This process will produce ####

* An 'ngrams' model file which filters out ngrams deemed unimportant in the model which are not filtered out via the British National Collection (BNC) stopwords list.
* A predictive model for CoreSC classification of sentences - by default a CRF model but optionally an SVM model.


#### Step 1: Data setup ####

1. The training tools require your training data to be in XML format either SciXML or Pubmed DTD. The documents need to be in one directory (the tools do not handle subdirectories at this time). The tool will create a cachedFeatures directory in your training corpus dir. This contains binary representations of all features from each XML paper. These files are big (usually about 10x bigger than the original XML) but save a lot of time if you want to retrain for cross validation or omit/include features or tweak the algorithm. If you need to use new features or change the representation of an existing feature in the model then you will need to delete the cachedFeatures directory contents.

2. 



### Adapt SAPIENTA to use a different machine learning algorithm ###

TODO