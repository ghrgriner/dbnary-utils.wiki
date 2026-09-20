[under construction]

The DBnary documentation mentions [Wikidata](https://en.wikipedia.org/wiki/Wikidata), and it's worth discussing
Wikidata here as well because of its similarities. For example, readers of this repository may wonder whether they
should look into extracting data from Wikidata in addition to or instead of from DBnary / Wiktionary.

Wikidata is a project of the Wikimedia Foundation (the organization that sponsors Wikipedia and Wiktionary). Like DBnary, Wikidata is a graph database with lexical information that can be queried using SPARQL. Wikidata is not an interface to Wiktionary, but it's possible that a Wiktionary page pulls data from Wikidata.

At this point, we recommend readers read the Wikidata documentation (links TBD), as we will not give a complete overview here and instead only repeat some points for emphasis.

Wikidata has supported lexemes since 2016. Lexemes can be entered in a large number of languages.
A lexeme is for a single language. Senses can be added to the lexeme. Translations can be added to each sense (linking to senses of lexemes of other languages). Synonyms (senses of other lexemes) can be added to each sense, and the same is true for other 'nym' relations. There is no functionality that we are aware of like the Wiktionary:Thesaurus project in the English-language Wiktionary.

Only CC0 data may be uploaded to Wikidata.

Wikidata has usage examples. However, it does not italicize, bold, or otherwise mark the lexeme in the example. (TBD: does it also have author-written usage examples or only citations? TBD: does it have a property for the translation of the usage example?)

For the most part, Wikidata has less lexical data than the Wiktionaries. For most languages, a lot less. See [here](DBnary-(Wiktionary)-vs-Wikidata-Counts) for some counts. 

The dump files from Wikidata can be downloaded, just like those from Wikipedia and Wiktionary. Fortunately, the lexeme data is separate, as
the dump file size (in September 2026) ranges between 0.5 and 1.5 G, depending on the format. This is for lexemes in all languages. For comparison, the English-language Wiktionary for the same month is 1.9 G.

It's good that the lexemes are offered as a separate download than the rest of the Wikidata, as the all-Wikidata downloads are much larger (103G - 254 G).

Wikimedia Foundation employees have indicated various aspects of the growth rate of Wikidata are not sustainable. See [Sarabadani's proposal](https://www.wikidata.org/wiki/User:ASarabadani_(WMF)/Growth_of_databases_of_Wikidata) and the [Mass-editing policy proposal by Pintscher, et al](https://www.wikidata.org/wiki/Wikidata:Requests_for_comment/Mass-editing_policy). This raises questions to us about its future, especially since it seems the lexical data content is pretty low currently compared to Wiktionary. 

### Wiktionary Uptake

Official use in the English-language Wiktionary is [prohibited, with a few exceptions](https://en.wiktionary.org/wiki/Wiktionary:Wikidata_policy). We're not sure what the policy is in other Wiktionaries.