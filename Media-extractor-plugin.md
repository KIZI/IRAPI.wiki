# Media-extractor - plugin for Apache Nutch 2
Below is described on media-extractor example how to implement plugin for Nutch 2. Purpose of Media-extractor plugin is to extract different media types from webpage,store and index them. Thus implemented extension points are `ParseFilter`,`IndexingFilter` and `IndexWriter`.
Primary it was implemented to crawl images, videos and audios, but the concept is reusable for any other entity (for example crawling articles).

## Prerequsities
* JDK 7
* ant
* download Nutch 2.3 from [http://nutch.apache.org/downloads.html](http://nutch.apache.org/downloads.html)
* prepare Nutch Eclipse project as shown in [this tutorial](https://wiki.apache.org/nutch/RunNutchInEclipse)

## Source preparation
1.  Copy plugin folder ([media-extractor](https://github.com/KIZI/IRAPI/tree/master/nutch-plugin/media-extractor)) to $NUTCH_HOME/src/plugin/

`cp -r media-extractor $NUTCH_HOME/src/plugin/media-extractor`

2. Import folder to Nutch eclipse project

![configure build path Eclipse](https://raw.githubusercontent.com/KIZI/IRAPI/master/wikipictures/importmediaextractor.png)

3. There will be red imports. It is because there is a little change in the native Nutch code - we need that NutchDocument return Media, so add it as a new package to _/src/java/org/apache/nutch/media_.

`cp media $NUTCH_HOME/src/java/org/apache/nutch/media`

![red imports Eclipse](https://raw.githubusercontent.com/KIZI/IRAPI/master/wikipictures/step_1_import_plugin.png)

4. Change _to org.apache.nutch.indexer.NutchDocument_ or copy from folder [modified_NutchDocument](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/modified_NutchDocument/NutchDocument.java).

`private List<Media> media;`

	`public void addMedia(List<Media> media) {`
		`this.media = media;`
	`}`

	`public List<Media> getMedia() {`
		`return media;`
	`}`

That is all changes in Nutch. Nothing more.

## Plugin configuration files
[example nutch-site.xml](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/conf/nutch-site.xml)

* add plugin to used plugins

` <property>`
        `<name>plugin.includes</name>`
        `<value>protocol-http|protocol-httpclient|urlfilter-regex|parse-(xmlhtml|html|more|metatags)|media-extractor|indexer-solr|index-(basic|anchor|metadata|more)|scoring-opic|urlnormalizer-(pass|regex|basic)|language-identifier</value>`
`</property>`

* set path to media_multi_index.properties file

<property>
  <name>media.extractor.index.pool.mapping.file.path</name>
  <value>NUTCH_CONFIGURATION_PATH/media_multi_index.properties</value>
  <description>
      mapping configuration for separate index strategy
      example format of line for media type "video" and solr core "videocore" is:
      
	video_solr_url=http://localhost:8983/solr/videocore
	video_batch_size=100
	video_use_auth=false
	   
	for secure access:
	video_use_auth=true
	video_auth_username=username
	video_auth_passwd=password
  </description>
</property>

### media_multi_index.properties are properties used for determine the index cores setting

[example media_multi_index.properties](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/conf/media_multi_index.properties)
- jak sbuildit

## Plugin configuration files

- jak testovat


- TODO : popis funkcionality pro samotny kod a popis trid

## MediaParseFilter

## Data serialization
-  [SaveMediaStrategy](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/SaveMediaStrategy.java)

## Extractors
- ExtractorFactory
### NodeWalkExtractor
 - example class is 
### PlainPatternExtractor
### DOMExtractor



## [MediaSOLRIndexWriter](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/indexwriter/media/MediaSOLRIndexWriter.java)
- IndexPool, IndexProxy
- importatnt for indexing and also for cleaning! jobs
## MediaIndexingFilter