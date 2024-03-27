This application was written to convert the Common Terminology Criteria for Adverse Events [CTCAE](https://ctep.cancer.gov/protocoldevelopment/electronic_applications/ctc.htm) Excel sheet into a format capable of being loaded into LexEVS. CTCAE provided MedDRA codes for each concept which were used to impose the MedDRA hierarchy upon the resulting OWL vocabulary. The NCI Thesaurus was used to attach codes to each concept before importing the spreadsheet into this process.

The inputs into this process were the Thesaurus annotated spreadsheet and the MedDRA llt.asc and soc.asc files.  A URI is specified for the output.

This application is dependent upon the [OWLKb](https://github.com/NCIEVS/ops-owl-applications/wiki/OWLKb)

![CTCAEMainProcessor](https://github.com/NCIEVS/ops-owl-applications/assets/2364871/e7eb3110-1ddf-457f-b1be-a9425c552574)
