How are lexical entries extracted? Here, we are referring to objects in the database of class `ontolex:LexicalEntry`.

## Answer

We'll answer this at a high-level with reference to the English-language Wiktionary. For exact details, the user will have to inspect the extractor code or query the DBnary authors. The description here is mostly from inspecting the extractor code. A high-level description of
the data model is also given in the [DBnary manuscript](http://www.semantic-web-journal.net/system/files/swj648.pdf). However, this description looks to be out-of-date (see below), and we haven't completely figured out via code inspection how the extraction works. (TBD: check later publications for up-to-date info.)

The original paper states that French lexical data is only extracted from the French-language Wiktionary, but this appears to no longer be true.

For example, the below query (from [Sina Ahmadi's helpful query generator](https://sinaahmadi.github.io/posts/sparql-query-generator-for-lexicographical-data.html)) returns results from the French Wiktionary as well as 11 others. The returned resource from the English Wiktionary is
`http://kaiko.getalp.org/dbnary/eng/_fra__pomme__Noun__1` and has 10 sense attributes.

    SELECT * WHERE {
        VALUES ?label {'pomme'@fr}
        VALUES ?pos {<http://www.lexinfo.net/ontology/2.0/lexinfo#noun>}
        ?lexeme a ontolex:LexicalEntry ;
                rdfs:label ?label ;
                ontolex:canonicalForm ?form ;
                lime:language ?lang ;
                lexinfo:partOfSpeech ?pos .

    FILTER(?lang = "fr")
    }

Similarly, replacing 'pomme' with 'كتاب' in the above queries and 'fr' with 'ar' gives 13 items returned. We observe that the Arabic Wiktionary is not yet extracted so it must be that the language of the extracted lexical entries is not limited to the languages whose Wiktionaries have been extracted.

The original paper states 'each lexical entry corresponds to one lemma, one etymology, and one part of speech'. We think this is more accurately stated as for each page, each lexical entry corresponds to one language, one etymology, and one part of speech (with the caveat that we're not sure if all languages are extracted). We omit 'lemma' from the definition after observing that the page for 'cabinets' (whose only definition is the plural of 'cabinet') does yield an English noun lexical
entry. Similarly, 'rafted' (whose only definition is the past and participle of 'raft') yields an English verb lexical entry. We also checked another Wiktionary and verified that 'Bücher' (whose only definition is various plural forms of 'Buch') does yield a German lexical entry. Note that 'cabinets', 'rafted', and 'Bücher' are all page names in their respective Wiktionaries. In the Russian Wiktionary, 'книги' does not yield a Russian noun lexical entry, even though it is an inflectional form (e.g., nominative plural) of 'книга' ('book'). This is likely because there is no page for 'книги', so presumably the Russian Wiktionary does not create pages for each inflectional form.

Returning to only the English Wiktionary, sense attributes for each lexical entry are extracted from the numbered list of definitions nested inside the part of speech section. We observe that 'cabinets', 'rafted', and 'Bücher' do not have sense attributes assigned (even though they have a numbered item to indicate the entry is a plural form or verb form, as appropriate, so we conclude senses are omitted for lexical entries for inflectional forms, although it isn't clear where in the extractor code this is occuring. 

## Comments

* TBD: Need to check if 'Lexeme' counts in dashboard include the foreign language terms.

* TBD: need to check if the 'Lexemes' column on dashboard is counting lexical entries. As noted above, this means it is counting inflectional forms for Wiktionaries where these forms have their own page (and otherwise it's not counting them). This also means different things are being counted than when WIktionary is counting lexemes, because for Wiktionary, inflectional forms don't get their own lexeme.

* We can probably count lemmas by counting lexical entries with at least one sense attribute