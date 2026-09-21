[under construction]

The DBnary documentation mentions [Wikidata](https://en.wikipedia.org/wiki/Wikidata), and it's worth discussing
Wikidata here as well because of its similarities. For example, readers of this repository may wonder whether they
should look into extracting data from Wikidata in addition to or instead of from DBnary / Wiktionary.

Wikidata is a project of the Wikimedia Foundation (the organization that sponsors Wikipedia and Wiktionary). Like DBnary, Wikidata is a graph database with lexical information that can be queried using SPARQL. Wikidata is not an interface to Wiktionary, but it's possible that a Wiktionary page pulls data from Wikidata.

At this point, we recommend readers read the Wikidata documentation, as we will not give a complete overview here and instead only repeat some points for emphasis. Some recommended links are:
* [Project page](https://www.wikidata.org/wiki/Wikidata:Lexicographical_data)
* [Documentation](https://www.wikidata.org/wiki/Wikidata:Lexicographical_data/Documentation)
* [Support for Wiktionary](https://www.wikidata.org/wiki/Wikidata:Wiktionary) and the page it links to at https://www.wikidata.org/wiki/User:Rua/Wikidata_for_Wiktionarians.
* TBD: find page with motivating examples

Lexemes can be entered in a large number of language. A lexeme is for a single language. Wikidata lexemes have an identifier that
starts with 'L' followed by a numeric id. The ids for senses and forms of the lexeme are derived by adding '-Sn' and '-Fn' where 'n' is a number. Note that this number if permanent. If 'L123-S1' and 'L123-S2' are created, and then 'L123-S1' is deleted, the id for 'L123-S2'
does not change. This seems beneficial over Wiktionary where senses usually don't have a permanent id. Hence, senses are identified in each DBnary version by their sequence, but this sequence number can change if the position in the sequence changes. 

Translations can be added to each sense (linking to senses of lexemes of other languages). Synonyms (senses of other lexemes) can be added to each sense, and the same is true for other 'nym' relations. In Wiktionary, synonyms are usually underspecified. That is, a synonym might link from a lexical entry or sense to a page. Perhaps he link to a linkical entry can be reasonably inferred, but linking to senses is usually not trivial, unless the lexical entry has only one sense.

There is no functionality that we are aware of like the Wiktionary:Thesaurus project in the English-language Wiktionary.

Only CC0 data may be uploaded to Wikidata. This facilates re-use of Wikidata lexemes, but it limits what, if anything, can be extracted from the Wiktionaries and inserted into Wikidata.

Wikidata has usage examples. However, it does not italicize, bold, or otherwise mark the lexeme in the example. (TBD: does it also have author-written usage examples or only citations? TBD: does it have a property for the translation of the usage example?)

For the most part, Wikidata has less lexical data than the Wiktionaries. For most languages, a lot less. See [here](DBnary-(Wiktionary)-vs-Wikidata-Counts) for some counts. 

The dump files from Wikidata can be downloaded, just like those from Wikipedia and Wiktionary. Fortunately, the lexeme data is separate, as
the dump file size (in September 2026) ranges between 0.5 and 1.5 G, depending on the format. This is for lexemes in all languages. For comparison, the English-language Wiktionary for the same month is 1.9 G.

It's good that the lexemes are offered as a separate download than the rest of the Wikidata, as the all-Wikidata downloads are much larger (103G - 254 G).

Wikimedia Foundation employees have indicated various aspects of the growth rate of Wikidata are not sustainable. See [Sarabadani's proposal](https://www.wikidata.org/wiki/User:ASarabadani_(WMF)/Growth_of_databases_of_Wikidata) and the [Mass-editing policy proposal by Pintscher, et al](https://www.wikidata.org/wiki/Wikidata:Requests_for_comment/Mass-editing_policy). This raises questions to us about its future, especially since it seems the lexical data content is pretty low currently compared to Wiktionary. 

### Wiktionary Uptake

Official use in the English-language Wiktionary is [prohibited, with a few exceptions](https://en.wiktionary.org/wiki/Wiktionary:Wikidata_policy). We're not sure what the policy is in other Wiktionaries and whether other Wiktionaries use Wikidata.

We observe
Wikidata use in a Wiktionary can take several forms. One form would be in the Wiktionary page actively extracts data from Wiktionary when the page is loaded. Another way the data might be used is that data might be copied into the wikitext of a page. Use in the first way would be 
easy to quantify, while use in the second way would not.