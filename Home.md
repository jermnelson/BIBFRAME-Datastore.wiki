BIBFRAME-Datastore wiki
========================
The BIBFRAME-Datastore project is a collection of [Fedora Commons][FC], 
[Elastic Search][ES], and [Fuseki Triplestore][FS] configuration files and
helper utilities for a [BIBFRAME][bf] linked-data store. This project is 
used as the data storage back-end for the Library of Congress's [BIBFRAME Catalog][BC] 
and Colorado College's [TIGER Catalog][TIGER] projects.

This project can be run as a standalone but is better utilized if the [Semantic Server][SEMSRV]
REST API is used to interact with the datastore.

*  [Installing](wiki/Installing) 

[BC]: https://github.com/jermnelson/bibframe-catalog
[bf]: http://bibframe.org/vocab/
[ES]: http://www.elasticsearch.org/
[FC]: http://fedora-commons.org/
[FS]: https://jena.apache.org/documentation/serving_data/
[SEMSRV]: https://github.com/jermnelson/semantic-server
[TIGER]: https://github.com/Tutt-Library/tiger-catalog
