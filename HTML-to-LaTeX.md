For publications, we transform HTML to LaTeX. Here we document the transformations.


## paragraphs

`<p>` --> new line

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

