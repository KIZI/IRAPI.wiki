## INDEXES
IRAPI is build on Apache Solr index. In the configuration file 

## SCHEMA.XML

Recommendation for first run of indexing. Add the dynamic field below to file schema.xml

`<dynamicField name="*" type="string" stored="true"  indexed="false"/>`

This matches any possible field name and stores its content to a string. Thanks this you can see what is indexed (names and content). 

## SOLRCONFIG.XML
In conf/solrconfi.xml

`  <dataDir>${solr.data.dir:/PATH_TO_YOUR_INDEX/solr-480/solr/cores/audio/data}</dataDir>`