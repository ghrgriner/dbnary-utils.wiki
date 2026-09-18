How are lexical entries and their senses extracted? Recall lexical entries are resources in the database of class `ontolex:LexicalEntry`.

## Answer

We'll answer this at a high-level. For exact details, the user will have to inspect the extractor code or query the DBnary authors. The description here is mostly from running test queries. A high-level description of the data model is also given in the [DBnary manuscript](https://doi.org/10.3233/SW-140147). However, this description looks to be out-of-date (see below), and we haven't completely figured out via code inspection how the extraction works. (TBD: check later publications for up-to-date info.)

The original paper states 'each lexical entry corresponds to one lemma, one etymology, and one part of speech'. We think this is more accurately stated as for each page, each lexical entry corresponds to one language, one etymology, and one part of speech (with the caveat that we're not sure if all languages are extracted and creation of lexical entries for pages whose only sense is an inflectional form
appears to be Wiktionary dependent).

### Lexical entries may be extracted that are not in the language of the Wiktionary

The manuscript linked above states that French lexical data is only extracted from the French-language Wiktionary, but this appears to no longer be true. Instead, it looks like for each extracted Wiktionary two lexica are created. One lexicon has lexical entries for the language of the Wiktionary. The other lexicon (sometimes) has lexical entries for other languages. We say 'sometimes' because for 13 of the Wiktionaries, the second lexicon has no lexical entries even in cases when the Wiktionary has foreign-language entries. The below query (given on the [Online Access page](https://kaiko.getalp.org/about-dbnary/online-access/)) returns the (currently) 56 lexica in the database.

    select distinct ?lexicon where {?lexicon a lime:Lexicon}

Note that half of the lexica returned have names ending in `dbnary_dataset` and the other half have names ending in `dbnary_exolex_dataset`.
It is the latter half that have the lexical entries from other languages.

The below query gets the lexical entry counts for each lexicon (for the lexica with entries).

    SELECT ?lexicon
        (count(?e) as ?ce)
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

It looks like thesaurus entries in the English-language Wiktionary are extracted. This is mentioned by Sérasset in [this](https://kaiko.getalp.org/about-dbnary/we-are-handling-thesaurus-entries-in-english-dataset/) news post from 2017. In the post he states these entries are extracted as pages (i.e., `dbnary:Page`) rather than lexical entries (`ontolex:LexicalEntry`). We don't have an example such an extracted page (TBD). 

Note that the project (in Wiktionary) is now called 'Wiktionary:Thesaurus'. It was previously called 'Wikisaurus' and the news post linked above and extractor code refers to it by its old name.

Thesaurus entries in the English Wiktionary are permitted for languages besides English. It's not clear if these are extracted.

There are currently (September 2026) n=2925 English-language thesaurus entries. The languages with the next highest numbers are Chinese with n=2214 and Hindi with n=306 entries. We emphasize these latter counts still refer to the English-language Wiktionary.

## Dashboard Counts

The dashboard counts for 'Lexemes' counts lexical entries only in the 'same-language' lexica (i.e., lexica whose names end in `dbnary_dataset`).

## Comments

* Comparing the dashboard 'Lexeme' counts between Wiktionaries should be done with caution, because inflectional forms may or may not be pages in the Wiktionary, which means they may or may not become lexical entries. The same caveat applies to any counts of the `exolex` datasets.

* Comparing the DBnary dashboard 'Lexeme' counts with Wikidata lexeme counts should be done with caution for the same reason, as the inflectional forms will be grouped under one lexeme in Wikidata.

* We can probably count lexical entries with at least one sense attribute to get counts that are more comparable across Wiktionaries.