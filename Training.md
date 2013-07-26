# Training SAPIENTA for Python

Currently SAPIENTA supports two primary machine learning mechanisms:

* There is full support for CRFs via the [crfsuite](https://github.com/chokkan/crfsuite) module.
* (Experimental) Support for SVMs is underway using the libsvm Python wrapper.
* Feature data can also be exported using the SVMLight format although this is experimental also.

The SAPIENTA machine learning training/testing framework currently works in three phases:

 * Preprocessing is carried out - during this stage, all testing and training data is read in, features are extracted (this involves using the C&C server to lemmatize and POS tag the data and the ngrams module is used to collect statistics about ngram frequency and help in selecting which ngrams to use as features).
 * Feature selection is carried out - the LocalMaxAber algorithm is used to determine which unigrams and bigrams should be used as features and stopwords can be filtered out at this stage also.
 * The third stage is the actual training of the model. The pre-cached features from phase one are loaded into memory and fed into crsuite or libsvm. Ngrams that were not picked during stage 2 are ignored.