## Background

On June 9, 2014, @shabanovd submitted [pull request #232](https://github.com/eXist-db/exist/pull/232) to eXist containing the following features:

> 1. latest metas storage;
> 2. lucene & ngram configuration java API;
> 3. chunk around match highlighter;
> 4. facet search java & xquery functions;
> 5. bugfixes.

This page was started to allow @shabanovd and others in the community to collaborate on documentation for these features. Thankfully, @shabanovd and @caseydawsonjordan have kindly offered to help. 

CAVEAT: This document should be considered a draft and may contain incorrect information; once completed and verified, it will be added to the eXist-db documentation.

## Latest Metas Storage

Metas Storage refers to a feature called Metadata Storage. Metadata Storage consists of two extensions, `metadata-interface` and `metadata-sleepycat`. 

The purpose of the Metadata Storage extension is to allow arbitrary metadata to be attached to documents stored in the database. Without this extension, eXist only stores limited metadata about documents: parent collection name, document name, date created, date modified, owner, and permissions. The Metadata Storage extension allows other kinds of metadata to be stored and associated with a document, rather than stored in the document itself or in a parallel metadata collection in the database (with all of the complexities of managing updates to the document and its metadata). For example, a publishing application may need to track the status of documents as they move through a publishing pipeline; browsing and querying the entire collection of documents by their status allows users to view documents as they move from draft to needs-review, reviewed, cleared, and finally published. 

Metadata Storage has been available in eXist for some time. The feature added to Metadata Storage in this pull request is the use of Lucene as the index for storing metadata.

### How to use Metadata Storage

Metadata Storage is enabled by setting two properties, `include.feature.metadata` and `include.feature.metadata.sleepycat`, to `true` in `extensions/build.properties` and rebuilding eXist.  No changes to `conf.xml` are needed for the module to work, but adding this to the `<modules>` portion of conf.xml doesn't hurt: 

    <module uri="http://exist-db.org/metadata" class="org.exist.storage.md.xquery.MetadataModule" />

**Note**: It is recommended to start using Metadata Storage with an empty database, to avoid inconsistency. This is because Metadata Storage assigns IDs to every database resource it is added to the database. If Metadata Storage is enabled with a database that already contains resources, those resources will not have IDs, and this could lead to inconsistency.

**Note 2**: For the case when starting the database with an empty database is not possible, the `md:check()` function scans the database and creates IDs and empty metadata sets for each resource found. It can run for a long time and will block the rest of the database while it runs. Stopping the database while it runs will leave the database in an inconsistent state. `md:check()` currently has no function documentation. Function documentation should be added.

### Function documentation for Metadata Storage

The full function documentation is available at <http://localhost:8080/exist/apps/fundocs/view.html?uri=http://exist-db.org/metadata>.  For the purposes of review during this documentation phase, [a PDF export of the module's function documentation](../Metadata%20Storage%20-%20XQuery%20Function%20Documentation.pdf) is made available for convenience.

**Note:** For some reason, this documentation doesn't appear automatically in the list of modules in the function documentation app, i.e., <http://localhost:8080/exist/apps/fundocs/browse.html?extensions=true>. Regenerating the documentation doesn't fix this. The only way to see the function documentation is to manually enter the `?uri=http://exist-db.org/metadata` URL parameter.

### How to create/set a field with Metadata Storage

```xquery
md:set-value-by-url("/db/document-or-collection", "key", "value")
```

If the URL provided exists, the function returns an ID for the key-value pair metadata, e.g., `72aaa840-f227-11e3-a2e2-6003088bd9ba`.

### How to get a value by key

```xquery
md:get-value-by-url("/db/document-or-collection", "key")
```

return meta's value

### Sample query to retrieve documents by metadata value

```xquery
md:document-by-pair("key", "value")
```

return sequence of documents that have give meta

### Delete meta

```xquery
md:delete($document, "key")
```

### Each resource in the database has a unique Metadata Storage ID

Each database resource has a unique Metadata Storage ID assigned when a resource created first time. The ID does not change when resources are moved. This means that IDs are not dependent upon a resource's location (path) in the database.

to get resource's id:
```xquery 
md:uuid-by-url("/db/document-or-collection")
```

to get document by id
```xquery 
md:document-by-uuid("resource-uuid")
```


## Lucene & NGram Configuration Java API

eXist-db uses Lucene for its full text index and new range indexes, and currently uses Lucene 4.4 (as of [#45]( https://github.com/eXist-db/exist/pull/45).  eXist-db uses its own NGram index implementation.

Until now, eXist-db has lacked the following abilities for configuring Lucene & NGram indexes via Java API, which this commit now adds:

- ______
- ______

The Lucene & NGram Configuration Java API is [ ] enabled by default [ ] enabled by setting _____ in `extensions/local.build.properties`, _____ in `extensions/indexes/local.build.properties`, and _____ in `conf.xml`.

These APIs are [ ] documented in Java docs and understandable to a Java developer [ ] need more documentation in order to be put to use.


## Chunk Around Match Highlighter

This feature improves upon eXist-db's current match highlighting functionality.  eXist-db's current match highlighting function returns results like this:

    <root>
        <para>some paragraph with <hi><exist:match>mixed</exist:match></hi> content.</para>
        <para>another paragraph with <note><hi>nested</hi> inner</note> elements.</para>
        <para>a third paragraph with <term>term</term>.</para>
        <para>double match double match</para>
    </root>

This functionality does a good job in use cases where a full document is being shown with match highlights. But in the case when the focus is just on displaying the matches and their surroundings, eXist's current match highlighting produces too much data. The KWIC module (kwic.xql) library that ships with eXist mitigates this, but it becomes slow as the number of results grows. Chunk around match highlighting allows efficient chunking up of results, with the cutoffs clearly marked:

    <para><exist:cutoff/>with <hi><exist:match>mixed</exist:match></hi> cont<exist:cutoff/></para>

### How to use it

The chunk around match highlighter is only accessible from Java right now. For @shabanovd's original project, there wasn't a need for an XQuery function. Adding an XQuery function will require some way to configure what highlighter to use.

### Example

```java
    @Test
    public void chunkTests() {
        try (DBBroker broker = db.authenticate("admin", "pass")) {
            XQuery xquery = broker.getXQueryService();
            Sequence seq = xquery.execute("//para[ft:query(., 'mixed')]", null, AccessContext.TEST);

            String result = queryResult2String(broker, (NodeProxy)seq.itemAt(0), 5, LuceneMatchChunkListener.CHUNK);
        }
    }

    private String queryResult2String(DBBroker broker, NodeProxy proxy, int chunkOffset, byte mode) throws SAXException, XPathException {
        Properties props = new Properties();
        props.setProperty(OutputKeys.INDENT, "no");
        
        Serializer serializer = broker.getSerializer();
        serializer.reset();
        
        LuceneMatchChunkListener highlighter = new LuceneMatchChunkListener(getLuceneIndex(), chunkOffset, mode);
        highlighter.reset(broker, proxy);

        final StringWriter writer = new StringWriter();
        
        SerializerPool serializerPool = SerializerPool.getInstance();
        SAXSerializer xmlout = (SAXSerializer) serializerPool.borrowObject(SAXSerializer.class);
        try {
        	//setup pipes
        	xmlout.setOutput(writer, props);

        	highlighter.setNextInChain(xmlout);

        	serializer.setReceiver(highlighter);

        	//serialize
        	serializer.toReceiver(proxy, false, true);

        	//get result
        	return writer.toString();
        } finally {
        	serializerPool.returnObject(xmlout);
        }
    }

    private LuceneIndex getLuceneIndex() {
        return (LuceneIndex) pool.getIndexManager().getIndexById(LuceneIndex.ID);
    }
```


## Faceted Search Java & XQuery Functions

Until now, eXist-db's has lacked faceted search. But eXist-db includes Lucene 4.4's facet.jar, and thus includes [Lucene's dynamic faceting](http://blog.mikemccandless.com/2013/05/dynamic-faceting-with-lucene.html) abilities.
The following are links to descriptions of previous attempts to add faceted search to eXist-db:

- Ron van den Branden: <http://rvdb.wordpress.com/2010/10/06/mimicking-faceted-searching-in-exist/>
- Anne Schuth <http://www.anneschuth.nl/wp-content/uploads/2012/08/presentation-export.pdf>

This commit overcomes the shortcomings mentioned in these articles: speed, flexibility, and scalability.

### How to create a faceted index definition

- ____
- ____

### Function definitions

The `ft:facet-search()` functions are documented at <http://localhost:8080/exist/apps/fundocs/view.html?uri=http://exist-db.org/xquery/lucene>. (Until this function's documentation is available on exist-db.org, you can see it on your local development machine if you rebuild eXist-db with Dmitriy's commit and re-generate the function documentation.)

### Search all fields

There is "ALL" virtual field that can be used to query all fields for match.

### Sample query 

Taken from <http://markmail.org/message/ehowlbawledsfiv3>:

```xquery
ft:facet-search("/db", "cat1:(p* OR d*) key:value", 1000, fn:false(), (<count num="10">cat1</count>), (<sort type="string" reverse="false">cat3</sort>))
```

return

```xml
<results>
    <search uri="resource-url" score="score-value">
        ... (top node with matches here)
    </search>
    <facet-result>
        <node label="facet-label" value="number-here">
            <node label="sub-facet-label" value="number-here"/>
            ...
        </node>
        ...
    </facet-result>
</results>
```

## Other Bugfixes

The following notable bug fixes are included:

- _____
- _____