Author: Jeremy Nelson
Date: 2013-05-10

# BIBFRAME Library Holdings Keys

`bf:Holdings:{int}`  Core Redis Key for the BIBFRAME Entity with {int} being 
a global counter. This hash contains the BIBFRAME Properties for the 
[Holdings class][1].

To support the physical location of a printed monograph, serial, video 
media like DVD and Blu-ray, we use the [schema.org][2] Place's contentLocation
property to associate a [BIBFRAME Organization][3]'s [schema.org's Places][4] 
Place, for locations of material in the library to a BIBFRAME Library
Holding. 

Each Place can have one or more children (for example at
the Tutt Library we have a general Place designated as
"Reference" while within Reference there are sub-locations
such as "Tutt Reference North 2nd Floor") using [SKOS][6]'s broader and 
narrower properties for associated sets. So, the keys to represent the 
example above looks like:

The hash key, `bf:Organization:1:schema:Place:1` would be for Tutt Reference 
with a `label` of **Tutt Reference**. A set key of 
`bf:Organization:1:schema:Place:1:skos:narrower` would contain the hash key
`bf:Organization:1:schema:Place:2` which is the key for Tutt Reference 
North 2nd Floor.



[1]: http://bibframe.org/vocab/Holding.html 
[2]: http://schema.org/
[3]: http://bibframe.org/vocab/Organization.html 
[4]: http://schema.org/Place  
[5]: http://www.w3.org/2009/08/skos-reference/skos.html 




