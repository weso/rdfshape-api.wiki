# Basic usage

Possible use cases

* <a href="#Data">Validating RDF Data</a>
* <a href="#DataSchema">Validating RDf Data with a Schema</a>
* <a href="#DataSchemaNode">Validating a Node in a RDF Graph with a Schema</a>
* <a href="#ConvertData">Conversion between different RDF data formats</a>
* <a href="#ConvertSchema">Conversion between different Schema formats</a>
* <a href="#More">More examples and further information</a>

<h2 id="Data">Validating RDF Data</h2>

If "No Schema" option is selected, RDFShape can act as a simple online RDF validator with the custom options:

* By URI: Accepts an URI as input
* By File upload: Accepts an file as input
* By Input: Accepts a textarea as input

<h2 id="DataSchema">Validating RDF Data with a Schema</h2>

If "Schema" option is selected, then RDFShape validates both the syntax and the shape of RDF graphs. 

The Schema can be selected by URI, by File or by input. 

Once the validation has proceed, the system can generate a permalink with the result. 

As an example, the permalink for the [Issues example](http://www.w3.org/2001/sw/wiki/ShEx_Examples#Issues.2FUsers_Example) is [here](http://156.35.82.103:9000/validator?rdf=%40prefix+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E+.%0D%0A%40prefix+foaf%3A+%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2F%3E+.%0D%0A%40prefix+%3A+%3Chttp%3A%2F%2Fexample.org%2F%3E+.%0D%0A%40prefix+xsd%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E+.%0D%0A%0D%0A%3Aissue1%0D%0A+%3Astate++++++++%3Aunassigned+%3B%0D%0A+%3AreportedBy+++%3ABob+%3B%0D%0A+%3AreportedOn+++%222013-01-23%22%5E%5Exsd%3Adate+%3B%0D%0A+%3AreproducedBy+%3AThompson.J+%3B%0D%0A+%3AreproducedOn+%222013-01-23%22%5E%5Exsd%3Adate+%3B%0D%0A+%3Arelated+%3Aissue2+.%0D%0A%0D%0A%3Aissue2+%3Astate+%3Aassigned+%3B%0D%0A+%3AreportedBy+%3AMary+%3B%0D%0A+%3AreportedOn+%222013-06-12%22%5E%5Exsd%3Adate+.%0D%0A%0D%0A%3ABob%0D%0A+foaf%3AgivenName+%22Bob%22+%3B%0D%0A+foaf%3AfamilyName+%22Smith%22+%3B%0D%0A+foaf%3Ambox+%3Cmail%3Abob%40example.org%3E+.%0D%0A%0D%0A%3AThompson.J%0D%0A+foaf%3AgivenName+%22Joe%22%2C+%22Joseph%22+%3B%0D%0A+foaf%3AfamilyName+%22Thompson%22+%3B%0D%0A+foaf%3Ambox+%3Cmail%3Ajoe%40example.org%3E+.%0D%0A%0D%0A%3AMary+foaf%3Aname+%22Mary%22+.&syntaxRDF=TURTLE&schema=prefix+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0Aprefix+xsd%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0D%0Aprefix+%3A+%3Chttp%3A%2F%2Fexample.org%2F%3E%0D%0Aprefix+foaf%3A+%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2F%3E%0D%0Aprefix+shex%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2013%2FShEx%2Fns%23%3E%0D%0A%0D%0A%3CIssueShape%3E+%7B++++++++++++++++++++++++++++%23+A+Issue+shape%0D%0A++++%3Astate+%28+%3Aunassigned+%3Aassigned+%29%2C+++++%23+++has+a+state+with+2+possible+values%0D%0A++++%3AreportedBy+%40%3CUserShape%3E%2C+++++++++++++%23+++is+reported+by+a+user%0D%0A++++%3AreportedOn+xsd%3Adate%2C+++++++++++++++++%23+++is+reported+on+a+date%0D%0A++++%28+%3AreproducedBy+%40%3CUserShape%3E++++++++++%23+++can+optionally+have+2+properties%0D%0A++++%2C+%3AreproducedOn+xsd%3Adate++++++++++++++%23+++++reproducedBy%2FOn%0D%0A++++%29%3F%2C%0D%0A++++%3Arelated+%40%3CIssueShape%3E*+++++++++++++++%23+++is+related+to+several+other+issues%0D%0A%7D%0D%0A%0D%0A%3CUserShape%3E+%7B+++++++++++++++++++++++++++++%23+A+user+shape+can+have+either%0D%0A++++%28+foaf%3Aname+xsd%3Astring++++++++++++++++%23++name+or%0D%0A++++%7C+foaf%3AgivenName+xsd%3Astring%2B+%2C++++++++%23++several+given+names+and%0D%0A++++++foaf%3AfamilyName+xsd%3Astring++++++++++%23+++family+name%0D%0A++++%29%2C+%0D%0A++++foaf%3Ambox+shex%3AIRI+%3F++++++++++++++++++%23+mbox+Optional%2C+any+IRI%0D%0A%7D&cut=10)

<h2 id="DataSchemaNode">Validating a node in an RDF graph with a Schema</h2>

In this option, the system asks for a node in the RDF Graph that will act as the pointed node in the graph to start the validation process

<h2 id="ConvertData">Convert RDF Data</h2>

This option allows to convert between different RDF formats. 

The available formats are: Turtle, RDF/XML, RDF/JSON and N-Triples

<h2 id="ConvertSchema">Convert Schema</h2>

This option can be used to convert different representations of schema data. 

The available formats are: ShExC (Shape expression compact syntax), and the RDF formats (Turtle, RDF/XML, RDF/JSON, N-TRIPLES, etc.)

<h2 id="More">More examples and further information</h2>

More examples about ShEx can be found [here](http://www.w3.org/2001/sw/wiki/ShEx_Examples)

RDFShape is based on [Shexcala](http://labra.github.io/ShExcala/), a Shape Expressions processor which can be used as a command line tool. 