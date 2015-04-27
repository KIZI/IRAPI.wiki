##Info
Media-extractor plugin for Nutch 2 extracts media content from webpages.
Installation is described on wiki page [instalation&usage](https://github.com/KIZI/IRAPI/wiki/Media-extractor-plugin---installation&usage).
#Principle

##Parse phase
Most important is to have direct url of media and some describing text to be indexed. Because each provider has a very different approach how to serve their data, there is no easy general solution, so concept of focused _extractors_ was developed. 

_Extractor_ is an independent interface exposing method *extractMedia*. Classes implementing this
interface take webpage content (preprocessed or plain) and return a list of media. Before a web page is parsed an _extractor_ for this type of web page should be written. In _extractor_ it is described what to extract and how. Content is preproccessed and provided to extractors. More universal extractors collect mosty only url results are merged to avoid incomplete duplicates.

Extension point and most important class for the parse phase is [MediaExtractorParser](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/MediaExtractorParser.java).

There are three types of extractors [DOMExtractorJsoup](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/jsoup/DOMExtractorJsoup.java), [NodeWalkExtractor](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/nodewalkextractors/NodeWalkExtractor.java), [PlainTextExtractor](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/plaintex/PlainTextExtractor.java). Each type uses a different web page content representation as their names suggest.

Extractors are loaded via [ExtractorFactory](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/ExtractorFactory.java).
> In our project there was no need for a more complex solution, so in this time the implementation of this interface is hardcoded in [MediaExtractorParser](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/MediaExtractorParser.java) in method _setConf(final Configuration conf)_.

```java
@Override
	public void setConf(final Configuration conf) {
		this.conf = conf;
		try {
			this.enricher = new LinkedTVEnrciher(conf);
		} catch (Exception e) {
			LOG.error("linkedTv enricher error in initialization : " + e, e);
		}
		this.extractorFactory = new SimpleDirectLinkedTVFactory();
		this.nodeWalkExtractors = extractorFactory.loadNodeWalkExtractors(conf);
		this.jsoupDomExtractors = extractorFactory.loadDomExtractorsJsoup(conf);
		this.plainTextExtractors = extractorFactory.loadPlainTextExtractors(conf);
		this.saveMediaStrategy = new MediaMetadataStrategy();
		this.normalizer = new SimpleNormalizer();
	}
```

### Example Extractors
Folders [parse/media/jsoup](https://github.com/KIZI/IRAPI/tree/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/jsoup),[parse/media/plaintex](https://github.com/KIZI/IRAPI/tree/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/plaintex),[parse/media/nodewalkextractors](https://github.com/KIZI/IRAPI/tree/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/nodewalkextractors) contain example extractors representing some different types of extraction procedures.

* [ImageNodeExtractor](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/nodewalkextractors/ImageNodeExtractor.java) - represents possible solution **how to crawl images in Nutch.**
* [PlainPatternExtractor](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/plaintex/PlainPatternExtractor.java) searches only valid media urls in plain text (example http://video.com/video.mp4) and adds textual information from header tags.
* [OGExtractor](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/jsoup/OGExtractor.java) - extracts from _og:_ metadata
* [ExampleSimpleExtractor](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/jsoup/ExampleSimpleExtractor.java) - most common use case, information are in a well known structure.
* [YouTubeExtractor](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/jsoup/YouTubeExtractor.java) - special case for youtube links.
* [DownloadXMLExtractor](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/jsoup/DownloadXMLExtractor.java) - first finds url of XML metafile, download it and parse this file.

> Note: For some webpages it is necessary to fetch source html as it would be rendered in browser. To achieve this see [HtmlUnit library](http://htmlunit.sourceforge.net). With this library, you still have to change Nutch fetching, or somehow hack it (example duplicate fetching in parse phase only for this types).

![example extracting](https://raw.githubusercontent.com/KIZI/IRAPI/master/wikipictures/webpage_extract_example.png)

### Serialisation and store
After all media are extracted then it must be somewhere stored. In our project we save media to webpage metadata, because there was no need to have it in  a separate database. This solution can be easily changed accordingly to your project needs, serialization (and deseralization too) is via interface [SaveMediaStrategy](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/SaveMediaStrategy.java) and implementation is set again in [MediaExtractorParser](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/MediaExtractorParser.java) in method _setConf(final Configuration conf)_.
The principle of our solution is quiet simple, the metadata follows the following format: first is written how many media there are, then how many key-value pairs of information about one media is provided and then pairs itself.

![serialization format](https://raw.githubusercontent.com/KIZI/IRAPI/master/wikipictures/Serializationformat.png)

## Index phase
In the index phase there is just one goal, read data and index them properly to the correct and *multople SOLR cores (or machines)*. Because there are more SOLR cores the standard _SolrIndexWriter_ isn't usable. [MediaSOLRIndexWriter](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/indexwriter/media/MediaSOLRIndexWriter.java) is implementation of _IndexWriter_ and serves to this special purpose. Indexes are taken from [IndexPool](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/indexwriter/media/IndexPool.java) accordingly to their media type. Indexes configuration is written in configuration file [media_multi_index.properties](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/conf/media_multi_index.properties) which path has to be written in nutch-site.xml

```xml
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
```

## Cleanup
In [MediaSOLRIndexWriter](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/indexwriter/media/MediaSOLRIndexWriter.java) is implemented a basic delete mechanism. This job runs once per week and cleans all entries.

In our project we implemented also _out of box cleanup_ - on demand control in searching application. There is a special class [ResponseChecker] (https://github.com/KIZI/IRAPI/blob/master/search/src/main/java/eu/linkedtv/irapi/search/util/ResponseChecker.java), which writes to log each url that has other than 200 HTTP response code. Each day a piece of scripted code simply removes all logged url id from the indexes.

## Testing
Folder [media-extractor/src/test/](https://github.com/KIZI/IRAPI/tree/master/nutch-plugin/media-extractor/src/test/) contains  tests and useful methods like `getTestWebPage`, `printPageMediaInfo`, `runParsing` , which enable  to test your extractors out of box without Nutch (this saves a lot of time).