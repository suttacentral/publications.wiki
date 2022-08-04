For publications, we transform HTML to LaTeX. Here we document the transformations.


## paragraphs

```
<p>foo</p>
```

```

```

## unordered lists

```
<ul>
<li>foo</li>
<li>foo</li>
</ul>
```

```
\begin{itemize}
  \item foo
  \item foo
\end{itemize}
```

## ordered lists


```
<ol>
<li>foo</li>
<li>foo</li>
</ol>
```

```
\begin{enumerate}
  \item foo
  \item foo
\end{enumerate}
```

## definition lists

```
<dl>
<dt>foo</dt>
<dd>bar</dd>
<dt>foo</dt>
<dd>bar</dd>
</dl>
```

```
\begin{description}
   \item[foo] bar
   \item[foo] bar
\end{description}
```

## verses

```
<blockquote class='gatha'>
<p>a line of verse<br>
and another line</p>
<p>and a second verse<br>
and now it ends</p>
</blockquote>
```

```
\begin{verse}
a line of verse\\
and another line

and a second verse\\
and now it ends
\end{verse}
```

## quotations

```
<blockquote>
<p>That’s what I said!</p>
<p>And continue to say.</p>
</blockquote>
```

```
\begin{quotation}
That’s what I said!

And continue to say.
\end{quotation}
```

## emphasis

```
That <em>is</em> what I said.
```

```
That \emph{is} what I said.
```

## inline foreign words (i.e. not titles)

For languages that use Roman script, especially `pli` and `san`, use `\textit`:

```
<i lang='pli'>evaṁ</i>
```

```
\textit{evaṁ}
```

For languages that do not use Roman script, especially Chinese, define a macro per language:

```
<i lang='lzh'>漢語</i>
```

```
\textlzh{漢語}
```

## paragraph reference numbers

```
<p id="ud2.6:2.1">foo
```
```
\marginnote[ud2.6:2.1]{ud2.6:2.1}foo
```
```
\begin{enumerate}
  \item \marginnote[ud2.6:2.1]{ud2.6:2.1}foo
```

```
\begin{description}
   \item[foo] \marginnote[ud2.6:2.1]{ud2.6:2.1}bar
```

```
\begin{verse}
\marginnote[ud2.6:2.1]{ud2.6:2.1}
```

## notes

```
foo<a epub:type="noteref" href="#note-5" id="noteref-5" role="doc-noteref">5</a>

…

<li epub:type="endnote" id="note-5">
<p>bar  <a epub:type="backlink" href="#noteref-5" role="doc-backlink">↩</a></p>
</li>
```

```
foo\footnote{bar}
```

## main structure

```
<section id="frontmatter">
```

```
\frontmatter
```

```
<section id="mainmatter">
```

```
\mainmatter
```

```
<section id="backmatter">
```

```
\backmatter
```

## new pages

```
<section epub:type="imprint" id="imprint">
```

```
<section epub:type="halftitlepage" id="halftitlepage">
```


```
\newpage
```

## epigraph

```
<article class="epigraph">
<blockquote class="epigraph-text">
<p>a line of verse <br/>
and another line <br/>
and a third line <br/>
and now it ends.</p>
</blockquote>
<p class="epigraph-attribution">With Mucalinda (Mucalindasutta), Ud 2.1</p>
</article>
```

```
\epigraph{a line of verse \\and another line \\and a third line \\and now it ends. }{\textit{With Mucalinda (Mucalindasutta), Ud 2.1}}
```

## headings

Use unnumbered (starred) form for sectional headings. LaTeX, however, won’t add starred headings to ToC. Because LaTeX wants rather aggressively to add section numbering, it's best to control this explicitly. 

- star the sectional command
- `\addcontentsline{toc}{chapter}{foo}`: this adds it to the contents
- `\markboth{foo}{foo}`: this makes it available for page headers.

For snp.

Add all `h1` to ToC, regardless of class, etc.

```
<h1 {all}>foo</h1>
```
```
\chapter*{foo}
\addcontentsline{toc}{chapter}{foo}
\markboth{foo}{foo}
```

Add `h2` to ToC, but only if they are sutta titles.

```
<h2>foo</h2>
```

```
\section*{foo}
```

```
<h2 class="sutta-title heading">foo</h2>
```

```
\section*{foo}
\addcontentsline{toc}{section}{foo}
\markboth{foo}{foo}
```

