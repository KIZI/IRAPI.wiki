#IRAPI search
This wiki page is related to [IRAPI search](https://github.com/KIZI/IRAPI/tree/master/search) project.
IRAPI search is a demo web appliaction based on Jersey framework, which handles searching over crawled media data in SOLR indexes. It provides only one endpoint and returns results in JSON format.

## API
Resource: https://localhost/irapi/media-server/

```
 HTTP method: GET
 Response format: application/json;charset=utf-8
 Parameters: 
     q  --> query: can specify terms or phrases
          Example term       : q=Berlin
          Example multi-term : q=Berlin Picasso
          Example phrase     : q="Nelleke van der Kroght"
          Example both       : q="Nelleke van der Kroght" Picasso
     row --> number of items to retrive
          Default: 10
          Example: row=100
     media_type ---> specifies media type
          Value:image,video,audio,webpage
          Default: webpage
          Example: media_type=image
     boost ---> boost results with time (more current data are boosted)
          Value:true/false
          Default: false
     minHeight ---> minimum height for image
          Default:0
     minWidth ---> minimum width for image
          Default:0
     minRelevance ---> minimum relevance to return results
          Default:0,1
     debug ---> shows debug informations
          Value:true/false
          Default:false
```

## How to search over indexed data?
On the picture below are shown all steps of searching process.

![IRAPI workflow](https://raw.githubusercontent.com/KIZI/IRAPI/master/wikipictures/irapi_workflow.jpg)

1) Query is executed -> run focused search asynchronously
   * [focused crawler](https://github.com/KIZI/IRAPI/tree/master/focusedcrawler) can put query in direct web sites search fields and index results independently on Nutch. You can see commented code in [class MediaServer](https://github.com/KIZI/IRAPI/blob/master/search/src/main/java/eu/linkedtv/irapi/search/MediaServer.java).

2) Second phase is query execution.
   * Firstly are detected query type.
     * Application determines 3 types of query: term query consisting only from one word, phrase query constisting from phrase in quotation mark and multiquery - combination from first to types.

   * Next process of searching has several steps. First step tries to search on most precise fileds(title,..) with exact match, next step has less strict rules than previous and so on.

3-6) Results are merged,normalized, filtered and can be enriched with any other metadata

7) last step is conversion to JSON format provided by class [IrapiConvertor](https://github.com/KIZI/IRAPI/blob/master/search/src/main/java/eu/linkedtv/irapi/search/convert/IrapiConvertor.java)

## Example result with query
![example irapi media search](https://raw.githubusercontent.com/KIZI/IRAPI/master/wikipictures/irapi_result_2.png)

## Testing
All main functionalities are covered separately by test in folder [/search/src/test/java/eu/linkedtv/irapi/search/test](https://github.com/KIZI/IRAPI/tree/master/search/src/test/java/eu/linkedtv/irapi/search/test). Here are also only print tests (just print what's happening), this is very usefull for debugging, because there is no need to start server. 