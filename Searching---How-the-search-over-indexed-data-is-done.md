#IRAPI search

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
     thd ---> retrieve webpage-media with thd annotations
          Values: yes/no
          Default:no
          Example: thd=yes
             webpage: annotated content with THD
             media: on-request annotation of non empty title/description/alt
      media_type ---> specifies media type
          Value:image,video,audio,webpage
          Default:if null,then parsing from query param media_type, if both not specified then default is webpage
          Example: edia_type=image
      boost ---> boost results with time (more current data are boosted)
          Default: false
          Value:true/false
          Example: boost=true
      domain_source ---> specifies source
          Value: RBB, SV (upper case)
          Default: both
          Example: domain_source=SV
     minHeight ---> minimum height for image
          Default:0
     minWidth ---> minimum width for image
          Default:0
     minRelevance ---> minimum relevance to return results
          Default:0,1
```

## How to search over indexed data?
This wiki page is relative to (IRAPI search)[https://github.com/KIZI/IRAPI/tree/master/search] project.
IRAPI search is a demo web appliaction based on Jersey framework, which handles searching over crawled media data in SOLR indexes. It provides only one endpoint and returns results in JSON format. Detail workflow is shown on picture below.

![IRAPI workflow](https://raw.githubusercontent.com/KIZI/IRAPI/master/wikipictures/irapi_workflow.jpg)


Application determines 3 types of query: term query consisting only from one word, phrase query constisting from phrase in quotation mark and multiquery - combination from first to types.

Process of searching has several steps. First step tries to search on most precise fileds(title) with exact match, next step has less strict rules than previous and so on.