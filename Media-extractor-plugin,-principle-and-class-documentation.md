##Principle
Media-extractor plugin for Nutch 2 extracts media content from webpages. Most important is to have direct url of media and some describing text to be indexed. Because each provider has very different approach how to serve their data,

> Important notice this is no general solution for extracting video or audio, each provider has very different approach how to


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