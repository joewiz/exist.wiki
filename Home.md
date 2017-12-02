# Documentation

## Recommended Reading

### Screencasts

For the first steps with your freshly installed eXist-db, we suggest to watch the screencasts available on the [eXist-db homepage](http://exist-db.org).

### Beginners resources

If you are new to eXist-db, we recommend that you read these articles first:

  - [Quick Start](quickstart): How to download, install, and get up and running with eXist-db.

  - [Dashboard](dashboard): Using the package manager to install or remove packages.

  - [Getting Started with Web Application Development in eXist-db](development-starter): eXist-db provides a complete platform for the development of rich web applications based on XML and related technologies

  - [Indexing](indexing): Properly configured indexes have a huge impact on database performance\! Some expressions might run a hundred times faster with an index. Must read.

  - [Learning XQuery](learning-xquery): (For beginners) Tips and resources for learning XQuery for use with eXist-db.

  - [XQuery Support](xquery): (For advanced developers) In depth discussion of eXist-db's support for the XQuery language, including features and extensions.

  - [Tuning the Database](tuning): Tips and best practices for optimizing the performance of your queries.

You can search the entire documentation library using the search box to the right. If you have questions that you can't find the answer to here, see the articles [Troubleshooting](troubleshooting) and [Getting Help](getting-help).

## All Documentation

Besides these articles, you can search eXist-db's XQuery [function module library]({fundocs}/index.html).

### Getting Started

|                                                                                          |                                                                                                                          |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| [Quick Start](quickstart):                                                           | How to download, install, and get up and running with eXist-db.                                                          |
| [Advanced Installation Methods](advanced-installation):                              | How to install on a headless system; how to run as a background service.                                                 |
| [Dashboard](dashboard):                                                              | Using the Dashboard to install applications from the eXist-db.org public application repository.                         |
| [Getting Started with Web Application Development in eXist-db](development-starter): | eXist-db provides a complete platform for the development of rich web applications based on XML and related technologies |
| [Uploading Files](uploading-files):                                                  | How to get your data into eXist-db.                                                                                      |
| [Upgrade Guide](upgrading):                                                          | Upgrading from an older version of eXist-db.                                                                             |
| [Troubleshooting](troubleshooting):                                                  | Troubleshooting installation problems and other advanced installation topics.                                            |

Getting Started Links

### General

|                                            |                                                                                                                                                              |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Configuring Indexes](indexing):       | How to configure indexes (*must read*).                                                                                                                      |
| [Deployment](deployment):              | Alternatives for server deployment.                                                                                                                          |
| [Developer's Guide](devguide):         | Using various interfaces: XML:DB API, XML-RPC, REST, SOAP.                                                                                                   |
| [Using oXygen](oxygen):                | How to set up oXygen XML Editor for use with eXist-db.                                                                                                       |
| [Security](security):                  | Security features including authentication realms (LDAP, OAuth, OpenID), managing users and groups, changing passwords, and permissions and access controls. |
| [Server Configuration](configuration): | Configuring the server.                                                                                                                                      |
| [Tuning the Database](tuning):         | Tips and best practices for optimizing the performance of your queries.                                                                                      |
| [Package Repository](repo):            | Manage libraries & application packages (.xar) using eXist-db Package Repository.                                                                            |
| [Learning XQuery](learning-xquery):    | Tips and resources for beginners learning XQuery for use with eXist-db.                                                                                      |
| [XQuery Support](xquery):              | In depth discussion of eXist-db's support for the XQuery language, including features and extensions.                                                        |

General Links

### Documentation for Specific Features

|                                                     |                                                                                                                                                                                      |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Ant Tasks](ant-tasks):                         | How to automate tasks with Ant.                                                                                                                                                      |
| [Backup and Restore](backup):                   | How to backup/restore your database contents.                                                                                                                                        |
| [Configuring Triggers](triggers):               | How to configure triggers.                                                                                                                                                           |
| [Content Extraction](contentextraction):        | How to extract content from binary files.                                                                                                                                            |
| [HTTP-Related Functions](http-request-session): | The request and session modules contain functions for performing HTTP-related operations.                                                                                            |
| [JMX](jmx)                                      | Java Management Extensions (JMX) support.                                                                                                                                            |
| [Java Admin Client](java-admin-client):         | Using the Java client from the command line.                                                                                                                                         |
| [KWIC display module](kwic):                    | An XQuery module to easily produce a Keywords in Context (KWIC) output of search results.                                                                                            |
| [Lucene-based Full Text Index](lucene):         | Apache Lucene integrated into eXist-db's XQuery engine.                                                                                                                              |
| [Replication](replication):                     | Configure two or more eXist-db instances to work together to automatically synchronize documents.                                                                                    |
| [Scheduler Module](scheduler):                  | An optional module to schedule jobs.                                                                                                                                                 |
| [URL Rewriting and MVC Framework](urlrewrite):  | Simple-but-powerful URL rewriting and redirection. Provides some support for MVC (model-view-controller) and servlet-based pipelines.                                                |
| [The util module](util):                        | A module with numerous useful utility functions.                                                                                                                                     |
| [Validation](validation):                       | Validate XML documents.                                                                                                                                                              |
| [Versioning](versioning):                       | Versioning extensions.                                                                                                                                                               |
| [WebDAV](webdav):                               | How to setup your favourite WebDAV application.                                                                                                                                      |
| [ACL](security#ACLs):                           | Unix Style Access Control Lists                                                                                                                                                      |
| [XInclude](xinclude):                           | XInclude support in eXist-db.                                                                                                                                                        |
| [XForms](xforms):                               | XForms support in eXist-db (using betterFORM or XSLTForms).                                                                                                                          |
| [The xmldb module](xmldb):                      | Functions for manipulating database contents.                                                                                                                                        |
| [XQDoc](xqdoc):                                 | The format for documenting XQuery library and main modules.                                                                                                                          |
| [XQuery Update Extensions](update_ext.xml):         | Extensions to update document fragments from within an XQuery.                                                                                                                       |
| [XQuery Debugger](debugger)                     | A debugging interface to XQuery code on the server. This is functional, but incomplete (the client side in particular). We used emacs and vi as our main clients during development. |
| [XSL Transformations](xsl-transform)            | The transform module provides functions for directly applying an XSL stylesheet to an XML fragment within an XQuery script.                                                          |

Links to Documentation for Specific Features

### eXist-db Development

|                                                                                          |                                                                                                                          |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| [Getting Started with Web Application Development in eXist-db](development-starter): | eXist-db provides a complete platform for the development of rich web applications based on XML and related technologies |
| [Building eXist-db](building):                                                       | Compiling and building eXist-db from GitHub.                                                                             |
| [eXist-db Developer Manifesto](devguide_manifesto.xml):                                  | Guidelines for contributing to the eXist-db codebase.                                                                    |
| [Code Review Guide](devguide_codereview.xml):                                            | Notes on reviewing code during development.                                                                              |
| [Test Guide](xqsuite):                                                               | Perform XQuery tests with the XQuery unit test suite.                                                                    |
| [Log4J Logging Guide](devguide_log4j.xml):                                               | How use Log4J within eXist-db code.                                                                                      |
| [Developer's Guide to Modularized Indexes](devguide_indexes.xml):                        | Describes how modularized indexes work through a use case.                                                               |
| [A Beginners Guide to XRX with eXist](beginners-guide-to-xrx-v4.xml):                    | Describes how to use XForms to perform CRUD operations within an XRX framework.                                          |

Development Links

### Production use

|                                                                       |                                                   |
| --------------------------------------------------------------------- | ------------------------------------------------- |
| [Production use Good Practice](production_good_practice.xml):         | Best Practices for production environments.       |
| [Proxying eXist-db behind a Web Server](production_web_proxying.xml): | How to proxy eXist-db behind various web servers. |

Production Use Links

### External Libraries

The following is an incomplete list of libraries to connect eXist-db with other languages.

|                                                        |                                                             |
| ------------------------------------------------------ | ----------------------------------------------------------- |
| [XQJ](http://xqj.net/exist/):                          | An eXist-db driver for the XQuery API for Java (XQJ)        |
| [nodejs](https://github.com/wolfgangmm/existdb-node):  | node.js Client Module for the eXist-db Native XML Database  |
| [PHP](https://github.com/CuAnnan/php-eXist-db-Client): | A client that abstracts out the XML RPC calls for eXist-db. |
| [XQuery for Scala](https://github.com/fancellu/xqs):   | A Scala Library based on the XQuery API for Java (XQJ)      |

Links to External Libraries
