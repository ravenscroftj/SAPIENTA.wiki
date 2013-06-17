# Using the Perl annotator with SAPIENTA for Python

Currently since there is no Python implementation, the Perl annotation system is the only way to annotate papers using SAPIENTA.

In the partridge.cfg file, you'll need to set a couple of variables and make sure that they match the values in initialise.perl in the SAPIENTA code.

`SAPIENTA_PERL_DIR` must point to the directory containing the SAPIENTA perl scripts such as 'pipeline_for_sapient_crfsuite.perl'. 

`SAPIENTA_RESULT_DIR` must point to the output directory of the annotation results. This is always a subdirectory of the path listed under `$queue_home` in initialize.perl namely `$queue_home/processing/output/All/Test/Feature"

So for example, if my `$queue_home` is set as:

    $queue_home="/home/james/partridge/data/sapienta/queue/";

then the `SAPIENTA_RESULT_DIR` should look like this:

    SAPIENTA_RESULT_DIR="/home/james/partridge/data/sapienta/queue/processing/output/All/Test/Feature"