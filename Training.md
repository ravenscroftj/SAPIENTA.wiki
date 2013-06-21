In its current incarnation (as inherited from Christoph) the training system doesn't do much in the way of preprocessing. That is:

* No lemmatization (I've started [developing](wiki/lemmatization) a solution for this):
    * The commandline version of CandC supports lemmatization through `pos` but the web client doesn't offer this functionality
    * Perl version of SAPIENTA uses `morpha` as part of the lemmatization process. Again, this is not currently done in the python code.
* No n-gram extraction (i.e. choosing most frequent ngrams and only using those in the model)

There is no intelligent way to cross-train the data since the R code for choosing which papers should go in which folds has not been ported over and no wrapper has been provided. I have knocked together a script that reads foldTable.csv and extracts fold information from that. The most desirable solution would be a reimplementation of the fold generation script (currently written in R) in python.