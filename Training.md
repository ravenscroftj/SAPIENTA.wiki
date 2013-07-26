# Training SAPIENTA for Python

Currently SAPIENTA supports two primary machine learning mechanisms:

* There is full support for CRFs via the [crfsuite](https://github.com/chokkan/crfsuite) module.
* (Experimental) Support for SVMs is underway using the libsvm Python wrapper.
* Feature data can also be exported using the SVMLight format although this is experimental also.

## Using the training scripts

### crossval.py

crossval.py is the main entrypoint for training the system using cross fold validation - this is particularly useful if you want to try using or leaving out specific features or if you've made some changes to the code and want to test the accuracy of the system.

The script takes two main positional arguments. The first is the name of a fold table in CSV format. This should detail the names of each file in each fold. An example file can be found [here](http://doku.jamesravenscroft.net/~james/sapienta_files/foldTable.csv). The second argument is the path to the corpus. If this argument is omitted then the script assumes the corpus is in the same directory as the folds table.

Crossval can also allows you to specify which features to use or hold out of the training mechanism. You can specify features as a comma separated list at the commandline i.e.
    
    python crossval.py --features ngrams,verbs,triples /path/to/foldTable.csv

The full list of features is currently: ngrams, verbs, verbclass, verbpos, passive, triples, relations, positions. The script will fail if an invalid feature is passed as part of this argument.

The crossval.py script will automatically generate a number of log files in the corpus directory as well as a model for each fold.

The script generates CSV files detailing the f-measure for each class within each fold and the overall accuracy of the classifier. It also produces microaveraged results for all folds. These files also appear in the corpus directory. 

### train.py

train.py is used to train a standard model for an entire directory of papers (as opposed to crossval.py which is used specifically to hold folds of papers out of the model and test accuracy). 

Train requires two positional arguments: the name of the directory containing all of the papers to be used in the model and the name of a model file. It also supports the features option as discussed above.

## Training Mechanism breakdown

The SAPIENTA machine learning training/testing framework currently works in three phases:

 * Preprocessing is carried out - during this stage, all testing and training data is read in, features are extracted (this involves using the C&C server to lemmatize and POS tag the data and the ngrams module is used to collect statistics about ngram frequency and help in selecting which ngrams to use as features).
 * Feature selection is carried out - the LocalMaxAber algorithm is used to determine which unigrams and bigrams should be used as features and stopwords can be filtered out at this stage also.
 * The third stage is the actual training of the model. The pre-cached features from phase one are loaded into memory and fed into crsuite or libsvm. Ngrams that were not picked during stage 2 are ignored.

