How are pages extracted? What are the dashboard counts of vocables (=pages) counting?

## Answer

Pages are represented as items of type `dbnary:Page`. This has changed since the 2015 manuscript. At that time they were items of type `dbnary:Vocable`, which was a subclass of `LexicalEntry`. The dashboard still calls them 'Vocables' in the bar graph legends, but these are counts of `dbnary:Page` items.

Items of type `dbnary:Page` are created (1) from Wiktionary pages that contain a `LexicalEntry`; or (2) the item is the object of a 'nym' relationship; or (3) from Wiktionary pages in the `Wiktionary:Thesaurus` project (English Wiktionary only). In case (1), the page has attribute `dbnary:describes`. The values of this attribute are the lexical entries extracted.

In case (1) and (2), it looks like the page is placed in the graphs(s) depending on whether the language of the entry is the Wikipedia language or not.
For example, consider 'arm' in the English Wiktionary. This has English entries, so `dbnary-eng:arm` is a `dbnary:Page` item in the same-language graph <kaiko.getalp.org/dbnary/eng> and it has other-language entries, so `dbnary-eng:arm` is a `dbnary:Page` item in the other-language graph <kaiko.getalp.org/dbnary/eng_exolex>. The English-language entries from (3) have pages put into the same-language graph.

For an example of case (3), consider the German word 'Altersstil'. This is listed as a hypernym on the German Wiktionary page for [Stil](https://de.wiktionary.org/wiki/Stil),
but Altersstil does not itself have a German Wiktionary page. Nevertheless, the item
`dbnary-deu:Altersstil` item exists in the database of type `dbnary:Page`.

The naming convention for items of this type is simple. Pages in the main namespace (i.e., having the URL `http://en.wiktionary.org/wiki/foo`) have item name `dbnary-eng:foo` and the URI for this item is `http://kaiko.getalp.org/dbnary/eng/foo`. Spaces in the page name are converted to underscores if necessary. We've not sure about other special characters. For the thesaurus pages, the page `https://en.wiktionary.org/wiki/Thesaurus/foo` is also represented by an item with name `dbnary-eng:foo`. If a page exists in both the main namespace and the thesaurus, only one page item exists. It will have the properties from both the main namespace page and thesaurus page.

Wiktionary pages with names ending in `/translations` do not become `dbnary:Page` items. For example, the translations for the noun form of 'water' are at https://en.wiktionary.org/wiki/water/translations. However, the information for the lexical entries are on the page https://en.wiktionary.org/wiki/water, and hence in the database is it item `dbnary:water` that describes the lexical entries that have the translations as attributes.

Pages don't have the `rdfs:label` property, so they can't be selected using a label like a lexical entry can.

If you want to return one specific page from a query, you can select it using `VALUES` and its item name

    # 'SELECT dbnary-eng:amazing' will give an error
    SELECT ?item WHERE {
        VALUES ?item { dbnary-eng:amazing }
    }

But if the point is to just inspect the contents of a page object you can also just use the URI: http://kaiko.getalp.org/dbnary/eng/example

Below, is a modification of the output of Sina Ahmadi's SPARQL query generator with the page of the lexical entry also returned:

    SELECT * WHERE {
        VALUES ?label {'book'@en}
        VALUES ?pos {<http://www.lexinfo.net/ontology/2.0/lexinfo#noun>}
        ?lexeme a ontolex:LexicalEntry ;
                rdfs:label ?label ;
                ontolex:canonicalForm ?form ;
                lime:language ?lang ;
                lexinfo:partOfSpeech ?pos .
        ?page dbnary:describes ?lexeme;
                    a dbnary:Page.

    FILTER(?lang = "en")
    }

You can also inspect the page item associated with a lexical entry by faceted browsing. Click on the entry and then click on the page, which will be in the 'is `dbnary:describes` of' field. Note that items of other types might be in this field besides `dbnary:Page`. 

### Examples

| Page | Comment |
| :--- | :---    |
| [dbnary-eng:akimbo](http://kaiko.getalp.org/dbnary/eng/akimbo) | A page in the main namespace and not in the thesaurus. Its only attributes are `rdf:type` and `dbnary:describes` |
| [dbnary-eng:move_quickly](http://kaiko.getalp.org/dbnary/eng/move_quickly) | A page in the thesaurus but not the main namespace. It does not have the `dbnary:describes` attribute, but it has a number of 'nym' attributes, mostly from its thesaurus page, but also from other pages. | 
| [dbnary-eng:apex](http://kaiko.getalp.org/dbnary/eng/apex) | A page in the main namespace and the thesaurus. It has the `dbnary:describes` attribute with the lexical entries it describes in the main namespace page and also various 'nym' attributes from the thesaurus page. | 

### Thesaurus pages in other languages

It's hard to tell if these are included or not. We checked four German pages: 'Feigling', 'manchmal', 'sterben', and 'nicht wahr'. The last one had the thesaurus synonyms extracted and the first three did not. The Chinese pages we checked often had the same synonyms in both, so it was hard to tell. (TBD, but this is low priority)

### Dashboard counts

The dashboard counts count the same-language graph. Recall these do include (English language) thesaurus-only pages.

The query below matches the dashboard counts by counting pages in the database (rather than by querying the pre-computed counts). The 'other-language' counts in the 'exolex' datasets / graphs are also included as separate rows in this query. A caveat is the (new this month) Estonian data are in the graph http://kaiko.getalp.org/dbnary/ instead of http:kaiko.getalp.org/dbnary/est. And similarly for the 'exolex' Estonian data.

    SELECT ?g (COUNT(*) as ?count)
    WHERE {
        GRAPH ?g { ?s a dbnary:Page }
    }
    GROUP BY ?g
    ORDER BY ?g

### Counts of pages with lexical entries

The below query gives the count and percentage of pages that describe lexical entries.

    SELECT ?g
           ?nPages
           ?nPagesDescLexEnt
           (ROUND( ?nPagesDescLexEnt * 1000 / ?nPages) / 10.0 as ?pctPagesDescLexEnt) 
    WHERE {
        SELECT ?g
               (COUNT(?p) as ?nPages)
               (COUNT(IF(?descLexEnt, ?p, UNDEF)) as ?nPagesDescLexEnt)
        WHERE {
            GRAPH ?g { 
                ?p a dbnary:Page
                BIND(EXISTS { ?p dbnary:describes ?lexent .
                              ?lexent a ontolex:LexicalEntry
                            } as ?descLexEnt)
                     }
        }
        GROUP BY ?g
    }
    ORDER BY ?pctPagesDescLexEnt

Running the query shows there percentage of pages that describe lexical entries varies
widely by language, with a low of 50.5% (German) and a high of 100% (Indonesian, Latin, Turkish) with six other languages above 99%. It's possible that these percentage 
differences are due to differences in the extractors used for the various Wiktionaries.
In any case, we have not looked into this, as we consider the page counts to be of
less interest than counts of lexemes, senses, and translations.