### Team

H2GIS is composed of three qualified professionals in GIS and informatic sciences.
 * Erwan Bocher leads the project ([LAB-STICC- CNRS](http://www.lab-sticc.fr/)).
 * Nicolas Fortin is the lead programmer ([IFSTTAR - LAE](http://www.lae.ifsttar.fr/)). 
 * Gwendall Petit is in charge of the documentation and manages all public relations with the community users ([University of South Brittany, LAB-STICC- CNRS](http://www.lab-sticc.fr/)).

### Building

H2GIS uses Maven. To launch a full build (including tests), run the following command:

```bash
$ mvn clean install
``` 
During the build a report is generated thanks to [Corbertura](http://cobertura.github.io/cobertura/). 
Corbertura help you determine how well the unit testing and integration testing efforts have been, and can then be used to identify which parts of H2GIS need test coverage.

If you want to skip tests and Corberura report, please run :

```bash
$ mvn clean install -DskipTests -Dcobertura.skip=true
```


### Contributing

For legal reasons, contributors are asked to provide a contributor license agreement. 
We invite each contributor to send a mail to the [H2GIS developer] (http://h2gis.1099522.n5.nabble.com/H2GIS-developers-f3.html) mailing list.

The mail need to include the following statement:

*"I wrote the code, it's mine, and I'm contributing it to H2GIS for distribution licensed under the [LGPL 3.0] (http://www.gnu.org/copyleft/lgpl.html)."*

For a significant contribution, send a PR on GitHub and refer it in your message. For a single contribution join a patch to your mail.

### Documentation

H2GIS's documentation is located at http://www.h2gis.org/docs/dev/home/.

### Follow

You can follow [@H2GIS](https://twitter.com/h2gis) on Twitter.
