---
"@quartz-community/latex": patch
---

The render engine (KaTeX, MathJax or Typst) is loaded the first time a page has maths, instead of all three whenever the plugin loads. MathJax sets itself up as it loads, which added about 0.2s to every build and to each of its worker threads, also on sites without maths or with another engine.
