Welcome to the series wiki!

# Official documentation

The links on sourceforge are broken (as of writing). We can find up to date links to the project git repo and papers [on cliki](http://www.cliki.net/Series). The end user documentation is then [AIM-1082](ftp://publications.ai.mit.edu/ai-publications/pdf/AIM-1082.pdf), an MIT paper published on december, 1989.

Be sure to read the included [s-doc.txt](https://github.com/tokenrove/series/blob/master/s-doc.txt).

# API

To see the list of Series' verbs, see https://vindarel.github.io/series/ (considered a WIP).

# Books

This library first appeared in Guy Steele's [Common Lisp, the language (Appendix A)](https://www.cs.cmu.edu/Groups/AI/html/cltl/clm/node347.html).

Nice explanations on Series can be found in [Common Lisp recipes - problem solution approach](http://weitz.de/cl-recipes/) by Edmund Weitz (chap. 7-15, p.200).

# Articles

The Common Lisp Cookbook's page on [loop, iteration and mapping](https://lispcookbook.github.io/cl-cookbook/iteration.html) illustrates all its examples also with Series.

There is a nice article on Series on http://malisper.me/2016/04/13/loops-in-lisp-part-4-series/

> An alternative solution that makes functional programming just as fast as imperative programming is provided by the Series library. Series lets you write your program in a functional style without any runtime penalty at all!

https://fourier.github.io/lisp/2017/12/17/series.html ([discussion](https://www.reddit.com/r/lisp/comments/7rsfyn/testing_the_series_common_lisp_package/))

# Related projects

[Taps](https://github.com/mikelevins/taps) aims at offering conveniences for working with Series (`any`, `contains?`, `drop`, `filter`, `take`, `tails[-by]`,…).

[Folio2](https://github.com/mikelevins/folio2) integrates Series and FSet (the functional data structures).