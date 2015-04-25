# Media-extractor - plugin for Apache Nutch 2
Below is described on media-extractor example how to implement plugin for Nutch 2. Purpose of Media-extractor plugin is to extract different media types from webpage,store and index them. Thus implemented extension points are `ParseFilter`,`IndexingFilter` and `IndexWriter`.
Primary it was implemented to crawl images, videos and audios, but the concept is reusable for any other entity (for example crawling articles).

Principle and class documentation have separate wiki pages [Media-extractor-plugin,-principle-and-class-documentation](https://github.com/KIZI/IRAPI/wiki/Media-extractor-plugin,-principle-and-class-documentation).

## Prerequsities
* JDK 7
* ant
* download Nutch 2.3 from [http://nutch.apache.org/downloads.html](http://nutch.apache.org/downloads.html)
* prepare Nutch Eclipse project as shown in [this tutorial](https://wiki.apache.org/nutch/RunNutchInEclipse)

> Exact versions used are Nutch 2.3, hbase-0.94.14, gora 0.5, Solr 4.8

## Source preparation
* **1)** Copy plugin folder ([media-extractor](https://github.com/KIZI/IRAPI/tree/master/nutch-plugin/media-extractor)) to $NUTCH_HOME/src/plugin/

`cp -r IRAPI/nutch-plugin/media-extractor/   apache-nutch-2.3/src/plugin/media-extractor`

* **2)** Import folder to Nutch eclipse project

![configure build path Eclipse](https://raw.githubusercontent.com/KIZI/IRAPI/master/wikipictures/importmediaextractor.png)

* **3)** There will be red imports. It is because there is a little change in the native Nutch code - we need that NutchDocument return Media, so add folder [org/apache/nutch/media/model](https://github.com/KIZI/IRAPI/tree/master/nutch-plugin/org/apache/nutch/media/model) as new package to _NUTCH_HOME/src/java/org/apache/nutch/media_.

`cp -r IRAPI/nutch-plugin/media  apache-nutch-2.3/src/java/org/apache/nutch/media`

![red imports Eclipse](https://raw.githubusercontent.com/KIZI/IRAPI/master/wikipictures/step_1_import_plugin.png)

* **4)** Next step is change in `org.apache.nutch.indexer.NutchDocument`.
![red NutchDocument Eclipse](https://raw.githubusercontent.com/KIZI/IRAPI/master/wikipictures/red_nutchdocument.png)

 You can change code or copy already modified file from folder [modified_NutchDocument](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/modified_NutchDocument/NutchDocument.java).

```
private List<Media> media;

	public void addMedia(List<Media> media) {
		this.media = media;
	}

	public List<Media> getMedia() {
		return media;
	}
```

That is all changes in Nutch. Nothing more.

* **5)** Now there should stay red only those files that contains `JSOUP`dependencies. This will be solved after dependencies are resolved. See next steps.

![red jsoup dependencies](https://raw.githubusercontent.com/KIZI/IRAPI/master/wikipictures/red_jsoup_dependencies.png)

## Plugin configuration
> Plugin preparation to run with Nutch is good described on official [Nutch wiki]( http://wiki.apache.org/nutch/WritingPluginExample).

### Nutch-site.xml
Example [nutch-site.xml](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/conf/nutch-site.xml)

* add plugin to used plugins

```
<property>
        <name>plugin.includes</name>
        <value>protocol-http|protocol-httpclient|urlfilter-regex|parse-(xmlhtml|html|more|metatags)|media-extractor|indexer-solr|index-(basic|anchor|metadata|more)|scoring-opic|urlnormalizer-(pass|regex|basic)|language-identifier</value>
</property>
```

* configure index settings: path to media_multi_index.properties file

```
<property>
  <name>media.extractor.index.pool.mapping.file.path</name>
  <value>NUTCH_CONFIGURATION_PATH/media_multi_index.properties</value>
</property>
```

### Configure properties for indexing
File [media_multi_index.properties](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/conf/media_multi_index.properties) are properties used for determine the index cores setting.

`cp IRAPI/nutch-plugin/media-extractor/conf/media_multi_index.properties apache-nutch-2.3/conf/`

Format of one row is TYPE\_proprety\_name=VALUE . TYPE is a name of type (image,video,audio,webpage).

        video_solr_url=http://localhost:8983/solr/videocore
	video_batch_size=100
	video_use_auth=false
	   
	for secure access:
	video_use_auth=true
	video_auth_username=username
	video_auth_passwd=password

With this properties operates class [IndexPool](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/indexwriter/media/IndexPool.java).

### JSON dependency
> PLUGIN_HOME is usualy apache-nutch-2.3/src/plugin/media-extractor

PLUGIN_HOME/[ivy.xml](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/ivy.xml)
```
  <dependencies>
	<dependency org="org.jsoup" name="jsoup" rev="1.7.2"/>
  </dependencies>
```
PLUGIN_HOME/[plugin.xml](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/plugin.xml)
```   
<runtime>
      <library name="media-extractor.jar">
         <export name="*"/>
      </library>
	<library name="jsoup-1.7.2.jar"/>  
   </runtime>
```
### plugin.xml
[plugin.xml file](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/plugin.xml)

### Nutch build must know about new plugin
* in NUTCH_HOME/src/plugin/build.xml add 

```
<target name="deploy">
     <ant dir="media-extractor" target="deploy"/>
```

```
  <target name="test">
     <ant dir="media-extractor" target="test"/>
```

```
 <target name="clean">
    <ant dir="media-extractor" target="clean"/>
```

## Build
1. In NUTCH_HOME/**default.properties** don't forget to change javac.version= 1.6 to **javac.version= 1.7**
2. In NUTCH_HOME run `ant runtime`

> Offten there are problems with dependencies: it can help to run `ant -lib ivy deploy`, just to download dependencies to the right place.

## Solr setup
1. Download Solr from [lucene.apache.org/solr](http://lucene.apache.org/solr/mirrors-solr-latest-redir.html).
2. Setup Solr cores
  * copy [cores](https://github.com/KIZI/IRAPI/tree/master/solr-example-conf/simple_core) to SOLR_CORE_DIR 
      `cp -r IRAPI/solr-example-conf/simple_core ~/app/solr-5.1.0/server/solr/`
  * add each core to index
   ![add core to Solr](https://raw.githubusercontent.com/KIZI/IRAPI/master/wikipictures/solr_add_core.png)
   ![all cores in Solr](https://github.com/KIZI/IRAPI/blob/master/wikipictures/solr_all_cores.png)

3. Start Solr
  `./solr start -p 8983` => running on [http://localhost:8983/solr](http://localhost:8983/solr)
 
> More about setting and configuring Solr - ([Solr tutorial](http://lucene.apache.org/solr/4_2_1/tutorial.html), [example cores](https://github.com/KIZI/IRAPI/tree/master/solr-example-conf/cores),[Solr configuration tutorial](http://www.installationpage.com/solr/solr-configuration-tutorial-schema-solrconfig-xml/),[Core admin](https://wiki.apache.org/solr/CoreAdmin))

## Write Extractors
There is no easy general solution how to crawl images, video and audio urls. Each webpage has different approach how to serve data, so there is still need to write own extraction procedure. In this project we don't need any general solution how to load Extractors, so there is hardcoded class [SimpleDirectLinkedTVFactory](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/interfaces/SimpleDirectLinkedTVFactory.java). To implement own extractors change this class.

Only general working extractor is [ImageNodeExtractor](https://github.com/KIZI/IRAPI/blob/master/nutch-plugin/media-extractor/src/java/org/apache/nutch/parse/media/nodewalkextractors/ImageNodeExtractor.java).

More about `extractors` principle on wiki page [Media-extractor-plugin,-principle-and-class-documentation](https://github.com/KIZI/IRAPI/wiki/Media-extractor-plugin,-principle-and-class-documentation).

## Run crawling
Crawling scripts - see [Nutch command line options](https://wiki.apache.org/nutch/CommandLineOptions) in the simples way you can do:

   * `./bin/nutch inject /path/to/injectdir/`
   * `./bin/nutch generate -topN 10`
   * `./bin/nutch fetch -all`
   * `./bin/nutch parse -all`
   * `./bin/nutch updatedb -all`
   * `./bin/nutch index -D solr.server.url="http://localhost:8983/solr/webpage" -all`

>NOTE: Other Solr core urls are taken from conf/media_multi_index.properties

> I recommend you to run first indexing agains SOLR schema.xml with `<dynamicField name="*" type="string" stored="true" multiValued="true" indexed="false"/>`. You will then better see what fields and what content is indexed.


3. If everything goes well you could see in your index crawled data.

![Solr indexed result](https://raw.githubusercontent.com/KIZI/IRAPI/master/wikipictures/indexresult.png)

## Final note
Configuration of Nutch, Hbase, Solr and Media-extractor plugin together is not so easy. It takes me a month just to get it work somehow and another months takes make it work as I want. This tutorial from scratch with all installations (also installation ant, maven, setting JAVA_HOME, etc.) takes me whole day. So this is kindly advice to be patient and don't nerve yourself. 

Don't be afraid of any modification in code if you have other Nutch or Solr version.

Good luck.