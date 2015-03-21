Recommendation for first run of indexing. Add the dynamic field below to file schema.xml

`<dynamicField name="*" type="string" stored="true"  indexed="false"/>`

This matches any possible field name and stores its content to a string. Thanks this you can see what is indexed (names and content). 