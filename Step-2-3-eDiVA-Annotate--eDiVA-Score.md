# Step 2-3 eDiVA-Annotate + eDiVA-Score

Once you have produced the combined multisample VCF file, it is time to annotate all variants with eDiVA-Annotate and rank them  with eDiVA-Score.
If you have a locan instance of eDiVA database running (and have edited the python code to access it), the execution is simple:

~~~
nextflow run eDiVA-Annotate.nf \
        --OUTF ./ \
        --VCF testname.vcf \
        --CPU 2 
~~~

This routine performs the eDiVA-Annotate part, adding annotations from several information sources for all variants in the VCF, and automatically ranks them with eDiVA-Score script. 
The two steps are joined because eDiVA-Score requires eDiVA-Annotate input columns to be calculated on the fly.
Please contact us to have all details how to generate pre-calculated eDiVA-Scores for all exonic variants. (3rd party licenses impede us to directly distribute the full database)

**Output**

* CSV file with annotated variants and scores 
    * combined.variants.supplement.ranked.csv

-----

# Docker execution
This is the only step that requires two images running at the same time:
* ediva:db ad mysql server
* ediva:code to execute the query

* Follow the instrution to edit the nextflow.config file for your samples and to access the ediva:db
* Launch the mysql server ediva:db
    * docker run --detach --name=ediva_db_instance --env="MYSQL_ROOT_PASSWORD=mypassword" mysql
* Then run the annotation with nextflow as follows:

~~~
nextflow run eDiVA-Annotate.nf \
        --OUTF ./ \
        --VCF testname.vcf \
        --CPU 2  \
        -with_docker ediva:code
~~~


-----

[[Step 4 eDiVa-Prioritize|Step 4 eDiVa-Prioritize]]