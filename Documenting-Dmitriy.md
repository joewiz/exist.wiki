## Background

On June 9, 2014, @shabanovd submitted [pull request #232](https://github.com/eXist-db/exist/pull/232) to eXist containing the following features:

> 1. latest metas storage;
> 2. lucene & ngram configuration java API;
> 3. chunk around match highlighter;
> 4. facet search java & xquery functions;
> 5. bugfixes.

This page was started to allow community contributions of documentation for these features. @shabanovd and @caseydawsonjordan have kindly offered to help.

## Latest Metas Storage

Metas Storage refers to a feature called Metadata Storage. Metadata Storage consists of two extensions, `metadata-interface` and `metadata-sleepycat`. 

The purpose of the Metadata Storage extension is to allow arbitrary metadata to be attached to documents stored in the database. Without this extension, eXist only stores limited metadata about documents: parent collection name, document name, date created, date modified, owner, and permissions. The Metadata Storage extension allows the following items to be stored:

- ____
- ____

The latest features added to Metadata Storage are:

- Use Lucene as the index for storing metadata

It is [ ] enabled by default [ ] enabled by setting `include.feature.metadata` to `true` and `include.feature.metadata.sleepycat` to `true` in `extensions/build.properties` and ____ in `conf.xml`.


## Lucene & NGram Configuration Java API

eXist-db uses Lucene for its full text index and new range indexes, and currently uses Lucene 4.4 (as of [#45]( https://github.com/eXist-db/exist/pull/45).  eXist-db uses its own NGram index implementation.

Until now, eXist-db has lacked the following abilities for configuring Lucene & NGram indexes via Java API:

- ______
- ______

Now, with this commit, eXist-db has the following abilities:

- _____
- _____

The Lucene & NGram Configuration Java API is [ ] enabled by default [ ] enabled by setting _____ in `extensions/local.build.properties`, _____ in `extensions/indexes/local.build.properties`, and _____ in `conf.xml`.

These APIs are [ ] documented in Java docs and understandable to a Java developer [ ] need more documentation in order to be put to use.


## Chunk Around Match Highlighter

Until now, eXist-db's match highlighting has had the following problems:

- _____
- _____

This commit fixes these problems.  

The Chunk Around Match Highlighter is [ ] enabled by default [ ] enabled by setting _____ in `extensions/build.properties` and ____ in `conf.xml`.


## Faceted Search Java & XQuery Functions

Until now, eXist-db's has lacked faceted search. But eXist-db includes Lucene 4.4's facet.jar, and thus includes [Lucene's dynamic faceting](http://blog.mikemccandless.com/2013/05/dynamic-faceting-with-lucene.html) abilities.
The following are links to descriptions of previous attempts to add faceted search to eXist-db:

- Ron van den Branden: <http://rvdb.wordpress.com/2010/10/06/mimicking-faceted-searching-in-exist/>
- Anne Schuth <http://www.anneschuth.nl/wp-content/uploads/2012/08/presentation-export.pdf>

This commit overcomes the shortcomings mentioned in this article.

### How to create a faceted index definition

- ____
- ____

### Sample query 

Taken from <http://markmail.org/message/ehowlbawledsfiv3>:

```xquery
ft:facet-search("/db", "cat1:(p* OR d*) cat2:something", 1000, fn:false(), (<count num="10">cat1</count>), (<sort type="string" reverse="false">cat3</sort>))
```

The faceted search Java & XQuery functions are [ ] enabled by default [ ] enabled by setting _____ in `extensions/build.properties`, _____ in `extensions/indexes/local.build.properties`, and _____ in `conf.xml`.


## Bugfixes

The following notable bug fixes are included:

- _____
- _____