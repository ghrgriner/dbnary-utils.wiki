## Table 1: Counts of senses, pages, and lexemes in DBnary and Wikidata

The table below gives counts of senses in DBnary and Wikidata, pages in DBnary, and lexemes in Wikidata. All counts below are in 1000s. Since DBnary extracts from Wiktionary, this is also a comparison of Wikidata and the underlying Wiktionaries.

This is a compilation of the counts on the [DBnary dashboard](https://kaiko.getalp.org/about-dbnary/dashboard/) and [statistics provided on the Wikidata website](https://www.wikidata.org/wiki/Wikidata:Lexicographical_data/Statistics/Counts_of_various_things_by_language) on September 17, 2026.

| Language | S DBn | S Wd | RS | P DBn | L Wd | RLP |
| :--- | --: | --: | --: | --: | --: | --: |
| Bulgarian | 19 | 0.2 | 1% | 27 | 0.2 | 1% | 
| Catalan | 577 | 0.3 | 0% | 421 | 0.4 | 0% |
| Czech | 105 | 25 | 24% | 83 | 31 | 37% | 
| Danish | 15 | 19 | 127% | 14 | 100 | 714% | 
| German | 241 | 20 | 8% | 487 | 242 | 50% | 
| Greek, Modern | 937 | 0.2 | 0% | 775 | 43 | 6% | 
| English | 1266 | 60 | 5% | 1466 | 75 | 5% | 
| Spanish | 175 | 21 | 12% | 125 | 66 | 53% | 
| Estonian | 22 | 5 | 23% | 26 | 83 | 319%  | 
| French | 708 | 33 | 5% | 611 | 31 | 5%    | 
| Irish | 2 | 0.1 | 5% | 2 | 0.1 | 5%       | 
| Finnish | 132 | 2 | 2% | 162 | 2 | 1%     | 
| Indonesian | 96 | 2 | 2% | 87 | 21 | 24%  |
| Italian | 99 | 26 | 26% | 90 | 65 | 72%   | 
| Japanese | 148 | 35 | 24% | 113 | 28 | 25% | 
| Kurdish | 184 | - | - | 167 | -  | -  | 
| Latin | 5 | 3 | 60% | 4 |   | 0%   | 
| Lithuanian | 443 | 0 | 0% | 532 | 0 | 0% | 
| Malagasy | 325 | 0 | 0% | 1079 | 0 | 0%  |
| Dutch | 248 | 3 | 1% | 779 | 4 | 1%  | 
| Norwegian | 27 | 84 | 311% | 24 | 68 | 283% |
| Polish | 169 | 4 | 2% | 144 | 4 | 3%  | 
| Portuguese | 107 | 177 | 165% | 62 | 5 | 8% |
| Russian | 537 | 19 | 4% | 488 | 102 | 21% | 
| Serbo-Croatian | 65 | 2.4 | 4% | 101 | 2 | 2% | 
| Swedish | 117 | 39 | 33% | 446 | 56 | 13% |
| Turkish | 370 | 3 | 1% | 218 | 2 | 1% | 
| Chinese | 204 | 4 | 2% | 201 | 4 | 2% |

L Wd = Lexemes (Wikidata); P DBn = Pages (DBnary); S DBn = Senses (DBnary); S Wd = Senses (Wikidata); RS = Ratio (S Wd / S DBn); RLP = Ratio (L Wd / P DBn)

## Discussion

Most languages have only a fraction of the senses in Wikidata as in DBnary (Wiktionary). However, a few languages (Danish, Portuguese, Norwegian) have more senses in Wikidata.

For some of the languages where the relative proportion is low, the number of senses is high. For example, using a somewhat arbitrary cut-off of 20,000 senses and limiting to the 28 Wiktionaries extracted to DBnary, there are 9 languages where the Wikidata count is more that the cut-off and 22 where the DBnary count is more than the cut-off. Of non-DBnary languages, two more in Wikidata exceed the 20k cut-off: Aragonese and Basque.

### Future work?

* We should probably add lexeme counts from DBnary as well. These are a closer comparator to Wikidata lexemes since different parts of speech are represented as different lexemes in Wikidata.  We don't think that words with the same part of speech and different etymologies are represented as different lexemes in Wikidata. (We could presumably check this by looking for duplicates.)

* This table was compiled by hand. We could write a SPARQL query to extract the data from both graphs. This shouldn't be too difficult as the queries used to generate [statistics provided on the Wikidata website](https://www.wikidata.org/wiki/Wikidata:Lexicographical_data/Statistics/Counts_of_various_things_by_language) are also provided. However, we found when attempting to run test queries that queries timed out or returned otherwise errors for all endpoints (WDQS, PetScan, TABernacle). We might need to download the lexeme data and run the query against our own database to avoid this.

* Add translation counts. This is easy for DBnary. For Wikidata, this should be easy with a query, but see previous bullet about queries timing out.

* Change DBnary lexeme counts to only count lexemes with senses. This should remove lexemes that are only inflectional forms. Similarly for DBnary page counts. Even though there are Wikidata lexemes also without senses, we don't think it makes sense to exclude lexemes without senses from the Wikidata counts, because these should not be inflectional forms.