How are translations extracted? Here, we are referring to objects in the database of class `dbnary:Translation`.

## Answer

We'll answer this at a high-level with reference to the English-language Wiktionary. For exact details, the user will have to inspect the extractor code or query the DBnary authors. The description here is mostly from inspecting the extractor code. A high-level description of
the data model is also given in the [DBnary manuscript](http://www.semantic-web-journal.net/system/files/swj648.pdf).

Translations are only counted in page sections with title 'Translations'. The code extracts translations from wikitext templates named 't+', 't-', 'tø', 't', 't-check', 't+check', 't-simple', 'tt', or 'tt+'.

The language of the translation is extracted from the first template parameter. The second parameter (the translation) cannot be the empty string. Usage information is in the third template parameter with any other parameters concatenated.

If the Wiktionary page has a lot of translations, the translations (usually for the whole page) are moved to a new Wiktionary page for performance reasons. The new page name ends in '/translations'. Translations from this other page are extracted when the 'see translation subpage' template is encountered. To avoid double-counting, the translation only from a specific section of the page are extracted. If the 'section link' template is encountered, templates are extracted from a user-specified page (which need not have the page name 'headword/translations').

## Counts in dashboard

The overall translation counts can be obtained from the following query:

    SELECT ?g (COUNT(*) as ?count)
    WHERE {
        GRAPH ?g { ?t a dbnary:Translation}
    }
    GROUP BY ?g
    ORDER BY ?g

The next three queries and maybe all four queries can be combined
to a single query since they all are just counting a partition
of the target language. (TBD: but very low priority, might not do.)

Counts by language can be obtained as expected:

    SELECT ?g ?lg (COUNT(*) as ?count)
    WHERE {
        VALUES ?lg { lexvo:tur lexvo:rus lexvo:por
                     lexvo:jpn lexvo:ita lexvo:fra 
                     lexvo:eng lexvo:deu lexvo:ell
                     lexvo:fin
                   }
        GRAPH ?g { ?t a dbnary:Translation;
                      dbnary:targetLanguage ?lg}
    }
    GROUP BY ?g ?lg
    ORDER BY ?g ?lg

Counts for 'other' can be obtained as follows:

    SELECT ?g (COUNT(*) as ?count)
    WHERE {
        GRAPH ?g { ?t a dbnary:Translation .
                   OPTIONAL { ?t dbnary:targetLanguage ?lg }
                   FILTER ( BOUND(?lg) && ?lg NOT IN (lexvo:tur, lexvo:rus, lexvo:por,
                                                      lexvo:jpn, lexvo:ita, lexvo:fra,
                                                      lexvo:eng, lexvo:deu, lexvo:ell, lexvo:fin))
                 }
    }
    GROUP BY ?g
    ORDER BY ?g

Note that in the dashboard and in the pre-computed counts in the 
'stats' graph, there is a 'missing' category not reported.
That is, the sum of the individual languages + `other` 
equals the total translations for only seven languages. (The total is the
`mul` value in the legend for the bar chart which is identical to the graph total we produce in the first query.)

For example, for Serbo-Croatian, the sum of the individual languages + other equals 173, 
while the total translations is 180. Inspecting the extractor code indicates that
the 'other' category does not count translations when the target language is not present.

These counts of translations with missing target language can be obtained as follows:

    SELECT ?g count(*)
    WHERE {
        GRAPH ?g {
           ?t a dbnary:Translation
           FILTER NOT EXISTS {?t dbnary:targetLanguage ?l }
        }
    }
    GROUP BY ?g
    ORDER BY ?g

It looks like the missing target language arises when the Wiktionary
language code cannot be mapped to a lexvo code. For example, in the
English Wiktionary page for 'bird', there is an translation entry for
'Cypriot Greek', for which Wiktionary uses a language code of 'el-cyp'.
However, there is no 'Cypriot Greek' in the lexvo codeset used in DBnary.

For dataset versions prior to '20200701', the sum of individual languages
and 'other' equals the value in 'mul'. Interested users will have to
inspect the code or ask the author if they want to know if 'other'
previously counted the missing values or if translations with missing target
language simply weren't output.

## Comments

* Translations from English to other languages recorded in the 'Translations' section of the page are counted. Translations from foreign language entries to English are not counted.

* It looks like any usage provided in a 'q' ('qualifier') template next to the translation is not extracted. We suspect this is a more frequent way of specifying usage information than as an additional parameter to the translation template. We suppose one problem with implementing this is that the qualifier is next to the translation template rather than embedded in it, but in practice, using commas to
delimit sets of translation and qualifier templates would probably be better than nothing.

* Language information is redundantly specified in a translation table entry. (We call a 'translation table entry' the content between the '{{trans-top}}' and '{{trans-bottom}}' parameter which creates a box that can be expanded to give all the translations for a given gloss.) The language is specified usually next to the bullet in plain text. For example, the 'German' row in the translation table entry for one sense of 'light bulb' is '* German: {{t+|de|Glühbirne|f}}, {{t+|de|Glühlampe|f}}, {{t+|de|Birne|f}}'. DBnary ignores the plain text language name next to the bullet. Note that the text next to the bullet also sometimes contains information other than the language, such as the script for languages where more than one script is used, and this is also ignored by the extractor.

* All the only counts stored in the 'stats' datasets for translation languages are displayed in the dashboard. A user who wants historical
  counts for other languages will need to download the archived datasets for analysis.