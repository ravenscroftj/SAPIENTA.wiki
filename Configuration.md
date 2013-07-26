 This guide assumes that you already have a trained annotation model ready for use. If you do not, you can [download one here](http://doku.jamesravenscroft.net/~james/sapienta_files/sapienta_model.tar.bz2). This model was trained using all of the papers in the [ART Corpus](http://www.aber.ac.uk/en/cs/research/cb/projects/art/art-corpus/). If you want to train your own model, have a look at [this document](wiki/Training) for some instructions and tips.

You will also need a copy of Kilgarrif's BNC word frequency list for the stop-word filter. You can find this [here](ftp://ftp.itri.bton.ac.uk/bnc/written.num.o5)

Below is an example configuration file for default use of SAPIENTA as a commandline annotation system. It uses the Python annotation method by default (the Perl annotator is now obsolete).

    #Configuration file for sapienta
    SAPIENTA_ANNOTATE_METHOD = "PYTHON" 

    #sapienta processor values
    SAPIENTA_MODEL_FILE     = "/path/to/all_papers.model"
    SAPIENTA_NGRAMS_FILE    = "/path/to/ngrams.pickle"
    SAPIENTA_STOPWORDS_LIST = "/path/to/written.num.o5"

That's all you need for local commandline annotation. You should be able to run `pdfxconv -a` against any valid SciXML, PubMedDTD or PDF scientific paper.

## Web interface and server
If you want to run SAPIENTA as a web service, you might want to [read this](wiki/ServerConfiguration)