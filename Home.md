# IRAPI
is a search engine for media (image, video, audio and webpage).
It was build for specific whitelisted hosts, but the concept is easily reusable for any other webpages.
 
### Search engine consists of three important parts - crawler, index, searching.
1. crawler : [media-extractor](https://github.com/KIZI/IRAPI/wiki/Media-extractor-plugin) plugin for [Apache Nutch](http://nutch.apache.org/)
2. index : [Apache Solr]([http://nutch.apache.org/) with specific [schema](https://github.com/KIZI/IRAPI/wiki/Index---Apache-Solr-cores-configuration) configuration for each media type
3. searching : [web application](https://github.com/KIZI/IRAPI/wiki/Searching---How-the-search-over-indexed-data-is-done) operating over indexed data 
