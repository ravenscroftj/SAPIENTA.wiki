 This guide assumes that you already have a trained annotation model ready for use. 

If you do not, you can download [all_papers.model](https://www.dropbox.com/s/ghasw5691jxi9zl/all_papers.model?dl=0), [ngrams.pickle](https://www.dropbox.com/s/powx8lpjwkjlm3e/ngrams.pickle?dl=0) and [written.num.o5](ftp://ftp.itri.bton.ac.uk/bnc/written.num.o5) from the respective links.

If you want to train your own model, have a look at [this document](Training) for some instructions and tips.

Below is an example configuration file for default use of SAPIENTA as a commandline annotation system. It uses the Python annotation method by default (the Perl annotator is now obsolete).

    #Configuration file for sapienta
    SAPIENTA_ANNOTATE_METHOD = "PYTHON" 

    #sapienta processor values
    SAPIENTA_MODEL_FILE     = "/path/to/all_papers.model"
    SAPIENTA_NGRAMS_FILE    = "/path/to/ngrams.pickle"
    SAPIENTA_STOPWORDS_LIST = "/path/to/written.num.o5"
    
    # C&C server location
    SAPIENTA_CANDC_SOAP_LOCATION = "http://localhost:9004"

**You should copy and paste the above into a file called sapienta.cfg and store it either in your working directory or in your home config directory (i.e. /home/<username>/.config/sapienta.cfg**

Remember you will also need to set up and install SAPIENTA and C&C on your machine. There are instructions for doing this [here](https://bitbucket.org/partridge/sapienta/src/b87ea41092e9a8c585baeaa2fe0b34326d899214/install.md?fileviewer=file-view-default)

That's all you need for local commandline annotation. You should be able to run `pdfxconv -a` against any valid SciXML, PubMedDTD or PDF scientific paper.