# SISSVoc Usage

This page is for people to note down their usage of SISSvoc, current approaches and issues:

## Rob Atkinson:
Currently using/supporting SISSVoc in a number of different contexts:
1) as part of a data integration capability for http://mapstory.org, a Geonode application for time series maps. [built as geenric Geonode extensions.]

SKOS is used to:
a)  manage data classifications and crosswalks reconciling different features in map layers, and ultimately expressed as Linked Data showing relationships. SISSVoc used as the service endpoint to expose that,
b) underpin a temporally ordered hierarchy (timescale with named eras) 

Note: SISSVoc itself mainly used because we do inferencing in RDF, but also critically combining SKOS with a deeper graph of dataset and links. So the architecture of one repo per concept scheme is not suitable, and I extend SISSVoc to allow scheme to be used as a qualifier for some operations.

2) OGC Knowledge Management Strategy
here I have reused the django-skosxl components to provide a CMS front end to manage SKOS content - (but retaining the ability to track changes to resources in GitHub -this planned Q1 2018). Again, SKOS content will be integrated with a deeper graph of knowledge artefacts, and SISSVoc will be one of several APIs supported. 
As part of this I will be driving some improved graph visualisations that combine SKOS hierarchy views with other types of network patterns.

3) (unfunded) Collaborating with UNSW to create an installer for the Geonode 
https://github.com/rob-metalinkage/geonode_ext_install
(chase them for future plans?)

4) Worked with Joseph Abhayaratna @ Australian Govt Linked Data Working Group to create an AWS installer for automated deployment of SISSVoc
https://github.com/rob-metalinkage/geonode_ext_install, branch = elda-only

### wishlist - short term
* Upgrade to latest ELDA and separate War build from configuration resources
* Use a shared configuration resource and make installers reference tagged versions
* Have continuous integration and testing managed centrally
* JSON-LD support

### wishlist - medium term
* better UI (more SKOS centric, more options, as per skosplay perhaps.)
* common API with RDA
* OAS documentation to specify API
* native python implementation of API (so can construct richer and more specific views (shapes of graphs) using programmatic techniques more efficiently, and reduce number of moving parts to install)

### must-haves
Ability for multiple SKOS concept schemes and other knowledge types to co-exist in a repository
