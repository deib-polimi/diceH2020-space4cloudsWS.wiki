## Build Dependencies
* Java 8 JDK
* Maven

Maven will take care of downloading every further dependency,
according to the provided `pom.xml` file.

## Runtime Dependencies
* Java 8 JRE
* SSH
* [AMPL](http://ampl.com)
* [Artelys Knitro](https://www.artelys.com/en/optimization-tools/knitro)
* [JMT](http://jmt.sourceforge.net)
* [GreatSPN](http://www.di.unito.it/~greatspn/index.html)

JMT and GreatSPN can be used interchangeably: it is possible to choose
either of the two via a configuration parameter.
The other runtime dependencies are necessary.
