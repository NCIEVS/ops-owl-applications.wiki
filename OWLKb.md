This application underpins most of the other applications in this set.  Its purpose is to read and manipulate the OWL files generated from the Protege editing software.  It is a wrapper for the [OWLAPI](https://github.com/owlcs/owlapi), developed and maintained by the University of Manchester. The purpose of the wrapper is to simplify the interaction with the OWLAPI and use labeling more familiar to the developers on the NCIEVS project.  It also has functions to output metrics about the loaded vocabulary, used for QA.

Another important dependency is [Lexical Tools (lvg)](https://lhncbc.nlm.nih.gov/LSG/Projects/lvg/current/web/index.html), which is used to handle unicode and ascii within the data.

All user interactions occur with the OWLKb class, obfuscating the complex work of the OWLAPI.

![OWLKb_data_diagram](https://github.com/NCIEVS/ops-owl-applications/assets/2364871/d8bf52ef-7ec3-45f1-9b6b-db67a9ee7870)
