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


#### Retrain the CRF Algorithm ####

1. The training tools require your training data to be in XML format either SciXML or Pubmed DTD. The documents need to be in one directory (the tools do not handle subdirectories at this time). The tool will create a cachedFeatures directory in your training corpus dir. This contains binary representations of all features from each XML paper. These files are big (usually about 10x bigger than the original XML) but save a lot of time if you want to retrain for cross validation or omit/include features or tweak the algorithm. If you need to use new features or change the representation of an existing feature in the model then you will need to delete the cachedFeatures directory contents.

2. Run C&C server and make sure you see "waiting for connections on 127.0.0.1:9004"

3. Enter the virtualenv in which SAPIENTA is installed

4. from the sapienta project directory run python sapienta/ml/train.py  /path/to/your/papers/dir /path/to/new/modelfile.model

5. The system will begin to extract features from papers - first generating a list of important ngrams and then training the CRF classifier and dumping it to the above named path. **You may see a message about not being able to find particular ngrams in a list during training. There is a bug around ngram extraction involving complex punctuation but the system still seems to be able to generate good models despite this. Ignore if it is not causing too many problems.**

6. You can test the classifier by changing the SAPIENTA_NGRAMS_FILE and SAPIENTA_MODEL_FILE values in your sapienta.cfg configuration file to point at your new models.

7. There is a crossval python script which will automatically train folds based on a csv table like [this one](https://bitbucket.org/partridge/sapienta/downloads/foldTable.csv).



### Adapt SAPIENTA to use a different machine learning algorithm ###

TODO