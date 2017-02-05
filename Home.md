# DPLA Service Hub Documentation
This project provides the source code and tools for converting different metadata vocabularies and file formats into [BIBFRAME 2.0](http://www.loc.gov/bibframe/docs/index.html) linked data stored in a RDF Triplestore. From this RDF Triplestore, we generate [ResourceSync](http://www.openarchives.org/rs/toc) feed for consumption by [DP.LA](https://dp.la/).

## Installing
Currently the only way to get the DPLA Service Hub software up and running is to build the project from source. 
The steps to do so are outlined in the [README.md](https://github.com/KnowledgeLinks/dpla-service-hub/blob/master/README.md). 

## Running
The DPLA Service Hub requires a running instance of the [Docker](https://docker.com) image [jermnelson/semantic-server-core](https://hub.docker.com/r/jermnelson/semantic-server-core/) that bundles a Blazegraph RDF Triplesstore and Fedora Commons Digital Repository. The easiest way to run this image with Blazegraph running on port 9999 and Fedora on port 8080 is:

    `docker run -p 8080:8080 -p 9999:9999 jermnelson/semantic-server-core:dev`

## Custom Jobs
* [Colorado College](cc.md) - Islandora/MODS metadata
* [Colorado State Publications](co-state-pubs.md) - Islandora/MODS metadata
* [Denver Public Library](dpl-dc.md) - Content DM/Dublin Core XML RDF
* [History Colorado](hs-csv.md) - Comma separated value (CSV) file 
* [Marmot](marmot.md) - Islandora/MODS and Marmot-custom metadata
* [University of Wyoming](uwy.md) - Islandora/MODS metadata
* [Wyoming State Library](wy-st.md) - PTFS XML