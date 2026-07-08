# Machine Annotated Data of the DutchSemCor project

The data in this repository is describe in the [DutchSemCor website](https://github.com/cltl/dutchwordnet.io).
This repository contains Dutch corpus data that was sense annotated by the machine. For the human annotated data see: [DutchSemCor](https://github.com/cltl/dutchsemcor_manual_annotations).

- MACHINE-SONAR
- MACHINE-DOMAINS
- MACHINE-IDIOMS-DSC-XML
- MACHINE-NAMED-ENTITIES

## machine domains

The data contains all the paragraphs in SONAR tagged with their corresponding domains (dutch labels). This tagging has been performed automatically by means of our domainTaggerDSC (also available to download).
One XML file has been created for each document in SONAR, and all the domains assigned to each paragraph for this SONAR document are contained in the XML file.
For each domain assigned to the paragraph, the confidence of the classifier is stored in the attribute ‘value’. All the XML files can be found in the folder DOMAINS_SONAR_XML.

[Download 1.6.MACHINE_DOMAINS.zip in DSC-XML](machine_domains/1.6.MACHINE_DOMAINS.zip)

## Machine idioms

1.7.MACHINE_IDIOMS_DSC.zip contains all the idioms detected automatically in the SONAR corpus in a DSC-xml file. For each idiom detected the following information is stored:

+ form: the canonical form of the idiom
+ idiom_id: the identifier of the idiom in Cornetto
+ lemma: the lemma of the example
+ pos: the part-of-speech
+ token_id: the token identifier of the example in the SONAR corpus

[Download 1.7.MACHINE_IDIOMS_DSC.zip in DSC-XML](machine_idioms/1.7.MACHINE_IDIOMS_DSC.zip)

## Machine Named Entities

Machine Named Entities contains all automatically annotated with the NER (see the content of the package [here](https://www.sgw.fsg.vu.nl/index.html)).

## Machine Sonar

The MachineSonarXML data contains the automatic annotation of all SONAR with our three WSD systems: 

* TIMBL
* SVM
* UKB

There is a file for each lemma. The lemma and its part-of-speech is contained in the name of the file (lemma.pos.xml), for instance the file timbl/meester.n.xml contains the automatic tagging by timbl of all the unannotated examples of the nouns meester in SONAR.
For each example there is a ‘token’ element under the general element ‘tokens’. For this token the token identifier in SONAR (token_id), the lexical unit identifier (sense) assigned by the annotator (timbl) with a certain value of confidence (confidence). The lemma and part-of-speech are also contained for verbosity.

[Download 1.4.1.MACHINE_SONAR_XML.zip in DSC-XML](machine_sonar/1.4.1.MACHINE_SONAR_XML.zip)
