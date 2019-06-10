# 用 pandoc 寫論文


* [Boilerplating Pandoc for Academic Writing](https://www.soimort.org/notes/161117/)
* [How to use Pandoc to produce a research paper](https://opensource.com/article/18/9/pandoc-research-paper)

注意其中 yaml 可以用這種寫法

```yaml
include-before: |
  ```{=latex}
  \copyrightyear{2018}
  \acmYear{2018}
  \setcopyright{acmlicensed}
  \acmConference[MODELS '18 Companion]{ACM/IEEE 21th International Conference on Model Driven Engineering Languages and Systems}{October 14--19, 2018}{Copenhagen, Denmark}
  \acmBooktitle{ACM/IEEE 21th International Conference on Model Driven Engineering Languages and Systems (MODELS '18 Companion), October 14--19, 2018, Copenhagen, Denmark}
  \acmPrice{XX.XX}
  \acmDOI{10.1145/3270112.3270118}
  \acmISBN{978-1-4503-5965-8/18/10}

  \begin{CCSXML}
  <ccs2012>
  <concept>
  <concept_id>10010405.10010489</concept_id>
  <concept_desc>Applied computing~Education</concept_desc>
  <concept_significance>500</concept_significance>
  </concept>
  </ccs2012>
  \end{CCSXML}

  \ccsdesc[500]{Applied computing~Education}

  \keywords{gamification, education, software design, UML}
  ```
```

## 筆記
終於可以用 markdown 寫論文了 ... 

https://git-journal.github.io/OpenSource/submit/GitJournal.html

雖然只是使用 pandoc 工具，但是卻整合了 markdown, yaml, bibtex, csl, citeproc, crossref, css, html, mathjax, .... 

感覺就像一路打怪升級，終於打到 boss 了 ...



## 未整理

* https://github.com/git-journal/OpenSource

需搭配 pandoc-citeproc 與 pandoc-crossref

* http://lierdakil.github.io/pandoc-crossref/
    * https://github.com/lierdakil/pandoc-crossref/releases/tag/v0.3.4.1


# 樣板

目前尚待改進 -- 引用文獻裡有 url 卻沒有連結！

https://github.com/citation-style-language/styles/blob/master/ieee-with-url.csl


測試 crossref 是否可解決

* http://lierdakil.github.io/pandoc-crossref/

下載 -- https://github.com/lierdakil/pandoc-crossref/releases/tag/v0.3.4.1


https://pandoc.org/demos.html

Markdown citations:

```
pandoc -s --bibliography biblio.bib --filter pandoc-citeproc CITATIONS -o example24a.html
pandoc -s --bibliography biblio.json --filter pandoc-citeproc --csl chicago-fullnote-bibliography.csl CITATIONS -o example24b.html
pandoc -s --bibliography biblio.yaml --filter pandoc-citeproc --csl ieee.csl CITATIONS -t man -o example24c.1
```
## JavaScript 資源

* https://github.com/Juris-M/citeproc-js