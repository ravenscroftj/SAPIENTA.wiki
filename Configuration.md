 This guide assumes that you already have a trained annotation model ready for use. 

If you do not, you can download [all_papers.model](https://www.dropbox.com/s/ghasw5691jxi9zl/all_papers.model?dl=0), [ngrams.pickle](https://www.dropbox.com/s/powx8lpjwkjlm3e/ngrams.pickle?dl=0) and [Kilgarrif#s BNC word frequency list (written.num.o5) here](ftp://ftp.itri.bton.ac.uk/bnc/written.num.o5)

If you want to train your own model, have a look at [this document](Training) for some instructions and tips.

You will also need a copy of Kilgarrif's BNC word frequency list for the stop-word filter. You can find this [here](ftp://ftp.itri.bton.ac.uk/bnc/written.num.o5)

Below is an example configuration file for default use of SAPIENTA as a commandline annotation system. It uses the Python annotation method by default (the Perl annotator is now obsolete).

    #Configuration file for sapienta
    SAPIENTA_ANNOTATE_METHOD = "PYTHON" 

    #sapienta processor values
    SAPIENTA_MODEL_FILE     = "/path/to/all_papers.model"
    SAPIENTA_NGRAMS_FILE    = "/path/to/ngrams.pickle"
    SAPIENTA_STOPWORDS_LIST = "/path/to/written.num.o5"
    
    # C&C server location
    https://bitbucket.org/partridge/sapienta/wiki/Configuration

That's all you need for local commandline annotation. You should be able to run `pdfxconv -a` against any valid SciXML, PubMedDTD or PDF scientific paper.