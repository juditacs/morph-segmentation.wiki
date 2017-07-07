This document describes the creation of the main dataset used during ML Jeju Camp.

# Hungarian Webcorpus

The dataset is derived from the [Hungarian Webcorpus](http://mokk.bme.hu/resources/webcorpus/) (Halacsy et al. 2004).
It is a 589M word web crawl.

# Morphological analysis

Morphological analysis is preformed using the HuNLP-GATE system and a simple heuristics (POS and lemma matching) for morphological disambiguation.

The output looks like this:

~~~
A       a
Cartographia    Cartographia
Kft.    kft .
Magyarország    Magyarország
legnagyobb      leg nagy obb
térképkészítő   térkép kész ít ő
cége    cég e
,       ,
a       a
Kartográfiai    kartográfia i
Vállalat        vállalat
jogutóda        jog utód a
,       ,
1954-ben        1 9 5 4- ben
alakult alakul t
.       .

~~~

The first column is the corpus itself and the second column is the morphologically segmented word form.
Sentences are separated by emtpy lines.
The full corpus is 737,538,118 lines long including empty lines (sentence boundaries).

# Filtering (preprocessing)

1. lowercasing
2. filtering all non-Hungarian words
  - Hungarian lowercase letters
  - punctuation: - (dash) and . (fullstop)
  - words have to contain at least one letter
3. filter most common 10k English words
  - English wordlist obtained from UMBC Webbase
  - manually removed the following tokens from this list:
      - `a`: this is an article in both Englis and Hungarian
      - `-lrb- -rrb-` denote brackets
4. filtering long words
  - words longer than 30 characters make up less than 0.0011% of all tokens and about 0.06% of all word types

## Command

The filtering scripts are available in the `scripts/` directory.
**They all use Python 3 and work differently in Python 2.**
 
~~~
zcat $WEBCORPUS_FULL | scripts/lower.py | scripts/filter_hungarian.py --contains-letter | scripts/^Clter_words.py data/webcorp/top10k_english_words | scripts/count.py | awk 'BEGIN{FS="\t"}{if(length($1) <= 25) print}' | gzip > data/webcorp/webcorp.segmented.freqs.gz
~~~

