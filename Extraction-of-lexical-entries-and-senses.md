How are lexical entries and their senses extracted? Recall lexical entries are resources in the database of class `ontolex:LexicalEntry`.

## Answer

We'll answer this at a high-level. For exact details, the user will have to inspect the extractor code or query the DBnary authors. The description here is mostly from running test queries. A high-level description of the data model is also given in the [DBnary manuscript](https://doi.org/10.3233/SW-140147). However, this description looks to be out-of-date (see below), and we haven't completely figured out via code inspection how the extraction works.

The original paper states 'each lexical entry corresponds to one lemma, one etymology, and one part of speech'. We think this is more accurately stated as for each page, each lexical entry corresponds to one language, one etymology, and one part of speech (with the caveat that we're not sure if all languages are extracted and creation of lexical entries for pages whose only sense is an inflectional form
appears to be Wiktionary dependent).

### Lexical entries may be extracted that are not in the language of the Wiktionary

The manuscript linked above states that French lexical data is only extracted from the French-language Wiktionary, but this appears to no longer be true. Instead, it looks like for each extracted Wiktionary two lexica are created. One lexicon has lexical entries for the language of the Wiktionary. The other lexicon (sometimes) has lexical entries for other languages. We say 'sometimes' because for 13 of the Wiktionaries, the second lexicon has no lexical entries even in cases when the Wiktionary has foreign-language entries. The below query (given on the [Online Access page](https://kaiko.getalp.org/about-dbnary/online-access/)) returns the (currently) 56 lexica in the database.

    SELECT DISTINCT ?lexicon WHERE {?lexicon a lime:Lexicon}

Note that half of the lexica returned have names ending in `dbnary_dataset` and the other half have names ending in `dbnary_exolex_dataset`.
It is the latter half that have the lexical entries from other languages.

The below query gets the lexical entry counts for each lexicon (for the lexica with entries). Note that this doesn't always match the counts in the dashboard (see section below).

    SELECT ?lexicon
        (COUNT(?e) as ?ce)
    WHERE {
        ?e a ontolex:LexicalEntry.
        ?lexicon lime:entry ?e.
    }

As another example, consider this query (similar to that generated using [Sina Ahmadi's query generator](https://sinaahmadi.github.io/posts/sparql-query-generator-for-lexicographical-data.html), a link to which is on the [DBnary Online Access page](https://kaiko.getalp.org/about-dbnary/online-access/)).

    SELECT * WHERE {
        VALUES ?label {'livre'@fr}
        ?lexeme a ontolex:LexicalEntry ;
                rdfs:label ?label ;
                ontolex:canonicalForm ?form ;
                lime:language ?lang ;
                lexinfo:partOfSpeech lexinfo:noun .

    FILTER(?lang = "fr")
    }

The query returns resources from the French Wiktionary as well as 11 others. One returned resource from the English Wiktionary is
`http://kaiko.getalp.org/dbnary/eng/_fra__livre__Noun__1` and it has 1 sense attribute. If we click on this resource, we see it is an entry
of `dbnary-eng:___en_dbnary_exolex_dataset`. One returned resource from the French Wiktionary is `http://kaiko.getalp.org/dbnary/fra/_fra__livre__nom__1` (or equivalently: `dbnary-fra:_fra__livre__nom__1`) and it has 11 senses. The French resource is an entry of
`dbnary-fra:___fr_dbnary_dataset`.

Similarly, replacing 'livre' with 'كتاب' in the above queries and 'fr' with 'ar' gives 13 items returned. We observe that the Arabic Wiktionary is not yet extracted so it must be that the language of the extracted lexical entries is not limited to the languages whose Wiktionaries have been extracted.

### Inflectional forms may be lexical entries

The English Wiktionary page for 'cabinets' (whose only definition is the plural of 'cabinet') does yield an English noun lexical entry (in `dbnary-eng:___en_dbnary_dataset`). Similarly, 'rafted' (whose only definition is the past and participle of 'raft') yields an English verb lexical entry in the same lexicon. Similarly, 'böcker' in the Swedish Wiktionary gives an Swedish noun lexical entry (`dbnary-swe:___sv_dbnary_dataset`)

The above may be unintentional, as checking the German Wiktionary by modifying the above queries for 'Bücher' (noun) and 'arbeitete' (verb) does not give lexical entries in `dbnary-deu:___de_dbnary_dataset`.

Similarly, in the Russian Wiktionary, 'книги' does not yield a Russian noun lexical entry, even though it is an inflectional form (e.g., nominative plural) of 'книга' ('book'). It's worth noting there is no page for 'книги', as the Russian Wiktionary apparently does not create pages for each inflectional form. Similarly 'читал' (masculine past singular of 'to read') generates a lexical entry in the English and Swedish 'exolex' datasets, but not in the Russian dataset.

### Extraction of senses

Returning to only the English Wiktionary, sense attributes for each lexical entry are extracted from the numbered list of definitions nested inside the part of speech section. We observe that 'cabinets', 'rafted', 'böcker', and 'Bücher' do not have sense attributes assigned (even though they have a numbered item to indicate the entry is a plural form or verb form, as appropriate, so we conclude senses are omitted for lexical entries for inflectional forms. However, it isn't clear where in the extractor code this exclusion occurs.

### Thesaurus entries in English Wiktionary

Thesaurus pages in the English-language Wiktionary result in objects of type `dbnary:Page`, not lexical entries. See the [Extraction of pages](Extraction-of-pages-(vocables)) wiki page for details.

## Dashboard counts

### Counts of lexemes / lexical entries

The dashboard counts for 'Lexemes' counts lexical entries only in the 'same-language' lexica (i.e., lexica whose names end in `dbnary_dataset`).

The query below matches the dashboard counts by counting lexical entries in the database (rather than by querying the pre-computed counts). The 'other-language' counts in the 'exolex' datasets / graphs are also included as separate rows in this query. A caveat is the (new this month) Estonian data are in the graph `http://kaiko.getalp.org/dbnary/` instead of `http:kaiko.getalp.org/dbnary/est`. And similarly for the 'exolex' Estonian data.

    SELECT ?g (COUNT(*) as ?count)
    WHERE {
        Graph ?g { ?s a ontolex:LexicalEntry}
    }
    GROUP BY ?g
    ORDER BY ?g

### Dashboard counts sometimes do not match counts of lexical entries in lexica

Counts of lexical entries in the `lime:Lexicon` items can be obtained with this query:

    SELECT ?lexicon
           (count(?e) as ?ce)
    WHERE {
        ?e a ontolex:LexicalEntry.
        ?lexicon lime:entry ?e.
    }
    GROUP BY ?lexicon

Currently (September 2026) running the above query gives smaller counts for five 
languages compared to the dashboard (English, French, Italian, German, Japanese).

We checked the German data (since the counts had the smallest difference of n=7) using
this query:

    SELECT  ?s ?p ?e
    FROM <http://kaiko.getalp.org/dbnary/deu>
    WHERE {
        VALUES ?lexicon {dbnary-deu:___de_dbnary_dataset}
        ?e a ontolex:LexicalEntry. 
        FILTER NOT EXISTS {
            ?lexicon lime:entry ?e
        }
        ?s ?p ?e.
    }

This shows that the 7 lexical entries not in the lexicon are blank nodes
(i.e., nodes that don't have an IRI assigned). These entries appear in
the SPARQL results as `nodeID://bNNNNNNN` where 'NNNNNNN' is a unique number.
They exist because the items are values of the `lexical_relation` attribute on
four (non-blank) lexical entries. The only attributes on each of the blank nodes
is their `rdf:type` and `ontolex:canonicalForm`. The following is an excerpt
from the Turtle file for one of the entries ...

    deu:lol__Abkürzung__1
        ...
        vartrans:lexicalRel [ rdf:type               ontolex:LexicalEntry;
                              ontolex:canonicalForm  [ ontolex:writtenRep
                              "lol*, LOL"@de ]
                            ]

The Turtle file indicates that only 7 lexical entries have the `vartrans:lexicalRel`
predicate. Note that even though the range of `ontolex:canonicalForm` 
is `ontolex:Form` the blank node defined in the Turtle file that is the
object of this property does not have this `rdf:type` property set, 
and in fact there are no blank nodes in the database of type `ontolex:Form` (see
below for more complete discussion).

The reason for the count difference between the dashboard and lexica is the same for the other
languages. The numbers for those languages are larger, so we didn't
inspect each item, but we ran queries of the form below to check the
properties for these blank nodes (and also queries replacing `?s ?p ?e` 
below by `?e ?p ?o`) and they
indicate that the blank nodes are values of the `lexical_relation` attribute
and have the `canonical_form` attribute.

    SELECT  ?p, count(*)
    FROM <http://kaiko.getalp.org/dbnary/deu>
    WHERE {
        VALUES ?lexicon {dbnary-deu:___de_dbnary_dataset}
        ?e a ontolex:LexicalEntry. 
        FILTER NOT EXISTS {
            ?lexicon lime:entry ?e
        }
        ?s ?p ?e.
    }
    GROUP BY ?p

### Other blank nodes in the database

Finally, this query gives all the items in the database that have a blank node as an object.

    SELECT ?type (COUNT(DISTINCT ?s) AS ?blankCount)
    WHERE {
        ?s a ?type .
        FILTER (isBlank(?s))
    }
    GROUP BY ?type

Running it indicates a large number of `ontolex:LexicalEntry` items and a small
number of other items: `vcard:voice` (n=2), `vcard:internet` (n=2), `vcard:work` (n=2),
`owl:Class` (n=198), `owl:Restriction` (n=207). The important fact for our purposes
is we don't have to worry about blank nodes when counting `dbnary:Page`,
`ontolex:Form`, or `ontolex:LexicalSense` items.

Note that there are a number of blank nodes in the database with no type assigned. 

     SELECT ?p, count(*) WHERE {
         ?node ?p ?o .
         OPTIONAL { ?node rdf:type ?type }
         FILTER (!bound(?type))
     }
     GROUP BY ?p

The above query returns 26 million node x property combinations.
24 million of these are nodes with the property `rdf:value`.  Inspecting the
first few lines of the Italian DBnary Turtle file suggests these
are primarily values of the attributes `skos:definition` and `skos:example` for senses.

### Counts and percentages of lexical entries with at least one lexical sense

The below query gives the total counts of lexical entries and the number and proportion of
these that have a lexical sense:

    SELECT ?g
           ?nLexEnts
           ?nLexEntsWSense
           (ROUND( ?nLexEntsWSense * 1000 / ?nLexEnts) / 10.0 as ?pctLexEntsWSense) 
    WHERE {
        SELECT ?g
              (COUNT(?le) as ?nLexEnts)
              (COUNT(IF(?hasSense, ?le, UNDEF)) as ?nLexEntsWSense)
        WHERE {
           GRAPH ?g { 
               ?le a ontolex:LexicalEntry
               BIND(EXISTS { ?le ontolex:sense ?s
                           } as ?hasSense)
                    }
       }
       GROUP BY ?g
    }
    ORDER BY ?pctLexEntsWSense

[Results (run query)](https://kaiko.getalp.org/sparql?default-graph-uri=&query=SELECT+%3Fg%0D%0A+++++++%3FnLexEnts%0D%0A+++++++%3FnLexEntsWSense%0D%0A+++++++%28ROUND%28+%3FnLexEntsWSense+*+1000+%2F+%3FnLexEnts%29+%2F+10.0+as+%3FpctLexEntsWSense%29+%0D%0AWHERE+%7B%0D%0A++++SELECT+%3Fg%0D%0A++++++++++%28COUNT%28%3Fle%29+as+%3FnLexEnts%29%0D%0A++++++++++%28COUNT%28IF%28%3FhasSense%2C+%3Fle%2C+UNDEF%29%29+as+%3FnLexEntsWSense%29%0D%0A++++WHERE+%7B%0D%0A+++++++GRAPH+%3Fg+%7B+%0D%0A+++++++++++%3Fle+a+ontolex%3ALexicalEntry%0D%0A+++++++++++BIND%28EXISTS+%7B+%3Fle+ontolex%3Asense+%3Fs%0D%0A+++++++++++++++++++++++%7D+as+%3FhasSense%29%0D%0A++++++++++++++++%7D%0D%0A+++%7D%0D%0A+++GROUP+BY+%3Fg%0D%0A%7D%0D%0AORDER+BY+%3FpctLexEntsWSense&format=text%2Fhtml&timeout=0&signal_void=on)

There is a very wide range of percentage of lexical entries with at least one sense. Polish has almost all of its lexical entries with a sense (all but one). Although we previously noted that German and Russian do not, we think, have inflectional forms extracted as entries, the percentage of lexical entries with senses are 73.8% and 96.4%, respectively. We're not sure if some inflectional forms slipped through or if there is some other reason for entries without senses. The languages with the lowest proportion of lexical entries with a sense are Serbo-Croatian (16.4%) and Swedish (21.3%). English is in the middle at 63.8%.

### Counts of lexical senses

The query below matches the dashboard counts by counting lexical senses in the database (rather than by querying the pre-computed counts).

    SELECT ?g (COUNT(*) as ?count)
    WHERE {
        GRAPH ?g { ?s a ontolex:LexicalSense}
    }
    GROUP BY ?g
    ORDER BY ?g

Note that as we expect, all lexical senses in the database are
the object of a statement `?e ontolex:sense ?s` for some entry `?e`
in a lexicon. That is, this query returns a count of 0:

    SELECT  count(*)
    WHERE {
        ?s a ontolex:LexicalSense . 
        FILTER NOT EXISTS {
            ?e ontolex:sense ?s .
            ?lexicon lime:entry ?e .
            ?lexicon a lime:Lexicon .
        }
    }

## Comments

* Comparing the dashboard 'Lexeme' counts between Wiktionaries should be done with caution, because inflectional forms may or may not become lexical entries. The same caveat applies to any counts of the `exolex` datasets.

* Comparing the DBnary dashboard 'Lexeme' counts with Wikidata lexeme counts should be done with caution for the same reason, as the inflectional forms will be grouped under one lexeme in Wikidata.

* We can probably count lexical entries with at least one sense attribute to get counts that are more comparable across Wiktionaries.