The real power of representing bibliographic information in Redis is through 
the use of semantically meaningful key-naming of entities and their features 
or properties. All keys in the BIBFRAME datastore use a prefix notation 
similar in concept to the [compact URI expressions][1] as used in the RDAa 
practice.
 
All BIBFRAME entities use a `bf` prefix. For two of the base BIBFRAME classes; 
[Creative Work][2] and [Instance][3] use the pattern of `bf:Work:{int}` or 
`bf:Instance:{int}` where {int} is a global incremental id for that pattern.

For the [Authority][4], [Annotation][5], subclasses are used instead of the base class. 

## Creative Work keys
`bf:Work:{int}` All bibframe Instances have a hash with the int being a global variable from the Redis data server.

`bf:Work:{int}:title` If the Work has a title, this key returns a hash of title information including other metadata schema standards like `rda:preferredTitleForTheWork`.

## Instance keys
`bf:Instance:{int}` All bibframe Instances have a hash at this key with the integer coming from the 
global `bibframe:Instance` incr variable in the Redis data server.

`bf:Instance:{int}:rda:identifierForTheManifestation` is a hash containing such sub-keys as `ils-bib-number` that contains the legacy ILS bibliographic number of a MARC21 record.


## Instance Supporting keys
`isbn-hash` All ISBN numbers are in this hash, givnt the isbn's bibframe:Instance 

`issn-hash` All ISSN numbers are in this hash, given an ISSN, returns the bibframe:Instance

[1]: http://www.w3.org/TR/rdfa-core/#s_curies
[2]: http://bibframe.org/vocab/Work.html
[3]: http://bibframe.org/vocab/Instance.html
[4]: http://bibframe.org/vocab/Authority.html
[5]: http://bibframe.org/vocab/Annotation.html
