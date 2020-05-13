
# Parsing References

- [PTAPG 1ed](https://dickgrune.com/Books/PTAPG_1st_Edition/BookBody.pdf)

## LL etc
- [2014: Adaptive LL(*) Parsing: The Power of Dynamic Analysis](https://www.antlr.org/papers/allstar-techreport.pdf)
- GLL combinators: https://github.com/djspiewak/gll-combinators

## LL(0) and SLR
- slides on SLR table: https://www.cs.colostate.edu/~cs453/yr2014/Slides/12-LR0-SLR.ppt.pdf
- conflicts: https://gist.github.com/DmitrySoshnikov/b8639c2cc39f8dc9ba95
- note about "lookahead": [Isn't an LR(0) parser using lookaheads as well?](https://stackoverflow.com/questions/29049554/)
- helpful examples! : https://www.cs.bgu.ac.il/~comp151/wiki.files/ps6.html#sec-2
- https://en.wikipedia.org/wiki/LR_parser#Constructing_LR(0)_parsing_tables

## LALR
- wikipedia: https://en.wikipedia.org/wiki/LALR_parser
- [DeRemer and Pennello 1982: Efficient Computation of LALR(1) Lookahead Sets](http://3e8.org/pub/scheme/doc/parsing/Efficient%20Computation%20of%20LALR%281%29%20Look-Ahead%20Sets.pdf)
- LALR via "CLR": https://www.geeksforgeeks.org/parsing-set-3-slr-clr-and-lalr-parsers/
- https://web.cs.dal.ca/~sjackson/lalr1.html

## LR(1)

## GLR, etc
- GLR parsing algorithms (253pp): https://pdfs.semanticscholar.org/2ff7/4ea9a0147318bc19e30c6d0f72e29a5f92c3.pdf
- slides on Tomita parser: https://user.phil.hhu.de/~kallmeyer/Parsing/Referat-Tomita.pdf

## Scannerless GLR
- wikipedia: https://en.wikipedia.org/wiki/Scannerless_parsing
- Visser 1997: http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.37.7828&rep=rep1&type=pdf
- [Denny and Malloy 2010: IELR(1)](https://core.ac.uk/download/pdf/82047055.pdf) (diss)
- [Denny 2010: PSLR(1): Pseudo-Scannerless Minimal LR(1) ....](https://tigerprints.clemson.edu/cgi/viewcontent.cgi?referer=https://www.google.com/&httpsredir=1&article=1519&context=all_dissertations) (~40pp)

## Other things to read

- [Parsec: Direct style monadic parser combinators for the real world](https://www.microsoft.com/en-us/research/publication/parsec-direct-style-monadic-parser-combinators-for-the-real-world/?from=http%3A%2F%2Fresearch.microsoft.com%2Fpubs%2F65201%2Fparsec-paper-letter.pdf)
- [One Parser to Rule Them All (Onward '15)](https://cdn.rawgit.com/iguana-parser/papers/master/onward15.pdf)
- [Optimizing Parser Combinators](http://scg.unibe.ch/archive/papers/Kurs16a-Compiler.pdf) -- seems PEG-oriented
- [The Essence of LR Parsing (Sperber & Thiemann 1994)](https://www.researchgate.net/publication/2744031_The_essence_of_LR_parsing), [journal version](https://dl.acm.org/doi/10.1145/349214.349219)

----
# Examples

## LR(1) but not LALR(1)

```
S → a E c
  → a F d
  → b F c
  → b E d
E → e
F → e
```

The problematic state:
```
E → e. {c,d}
F → e. {c,d}
```

## LALR(1) but not SLR

```
S → Aa | bAc | dc | bda
A → d
```

Another:
```
S → AaAb | BbBa
A → x
B → x
```
(In the original example, I think `x` was epsilon instead. I believe this works too, though.)

## SLR but not LR(0)

```
S → E
E → 1 E
E → 1
```

## LL(1) but not LALR(1)

```
S → ( X 
S → E ] 
S → F )
X → E ) 
X → F ]
E → A
F → A
A → ε
```
