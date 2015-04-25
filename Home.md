# IRAPI = media search engine
is a **media search engine**, which served within the LinkedTV project for retrieval of additional content (image, video, audio) from a curated list of web sites. It was build for special white-listed hosts, but the concept is easily reusable for any other. It could be used for **crawling images, video,  audio** or any anything else in specified webpage.

The IRAPI was developed on top of the [Apache Nutch 2.3](http://nutch.apache.org/), [Apache Solr 4.8](http://lucene.apache.org/solr/) and [Apache HBase](http://hbase.apache.org/) frameworks. These frameworks are used to gather information from the white-listed websites (Apache Nutch), store them (Apache HBase) and index them for fast retrieval (Apache Solr). All these frameworks are developed and maintained by the non-profit [Apache Foundation](http://www.apache.org/) and released under the open-source [Apache Licence 2.0](http://www.apache.org/licenses/LICENSE-2.0.html).

The functionality, dependencies, and the main technologies used for the implementation are described below and each part of the search engine has its own wikipage.
 
### Search engine consists of three important parts - crawler, index, searching.
1. crawler : [[media-extractor|https://github.com/KIZI/IRAPI/wiki/Media-extractor-plugin]] plugin for Apache Nutch 2.3
2. index : specific [schema configuration](https://github.com/KIZI/IRAPI/tree/master/solr-example-conf/cores) for Apache Solr 4.8
3. searching : [[web application|Searching---How-the-search-over-indexed-data-is-done]] operating over indexed data 

## Search engine with Apache
The selected frameworks represent the de facto standard in the open-source community, which provides a rich set of features as well as the availability of free support via the mailing lists. Nevertheless, it was necessary to perform some customization to cater for the specific LinkedTV needs, mainly related to the indexing of multimedia content (videos, podcasts).

### Crawler
[Apache Nutch 2.3](http://nutch.apache.org/) is used as a highly extensible and scalable web crawler. [Apache Nutch 2.3](http://nutch.apache.org/) can run on a single machine, but it can also run in a cluster ([Apache Hadoop](https://hadoop.apache.org/)). [Apache Hadoop](https://hadoop.apache.org/) allows for the distributed processing of large data sets across clusters of computers.
Plugin is a set of extensions, which correspond to the extension points defined by Nutch. Apache Nutch (in version 2.x) implements abstract storage layer, which enables to use a data store of choice. This abstraction is handled by [Apache Gora](gora.apache.org), a new source open source framework providing an in-memory data model and persistence for big data.

For Nutch we implement media-extractor plugin and must very little change the core source code. So rebuild is neccessary.
See wiki pages [instalation&usage](https://github.com/KIZI/IRAPI/wiki/Media-extractor-plugin---installation&usage) and [principle and class documentation](https://github.com/KIZI/IRAPI/wiki/Media-extractor-plugin,-principle-and-class-documentation). 

### Index
[Apache Solr](solr.apache.org) is an advanced search platform based on [Apache Lucene](lucene.apache.org). Major features are powerful full-text search, faceted search, near real-time indexing, database integration and more. Additionally, Solr provides comprehensive web-based administration interfaces.
This project provides an [example schema.xml configuration](https://github.com/KIZI/IRAPI/tree/master/solr-example-conf/cores) for media cores. 