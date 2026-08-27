# xepersian-algpseudocode

Persian localisation of the `algpseudocode` keywords, for algorithms in Persian
documents typeset with [XePersian](https://ctan.org/pkg/xepersian).

## Why

XePersian already ships `algorithmic-xetex-xepersian.def`. It is dated `2010/07/25 v0.2`,
it targets the `algorithmic` package which `algorithmicx` superseded, and it localises
exactly two keywords:

```latex
\def\algorithmicrequire{\if@RTL\textbf{ورودی:}\else\textbf{Require:}\fi}
\def\algorithmicensure{\if@RTL\textbf{خروجی:}\else\textbf{Ensure:}\fi}
```

Everything else — `if`, `then`, `else`, `while`, `for`, `repeat`, `until`, `function`,
`return` — is left in English in the middle of a Persian algorithm. This package covers
all sixteen keywords `algpseudocode` defines, plus the comment marker.

## Keywords

| | | | |
|---|---|---|---|
| `if` | اگر | `procedure` | رویه |
| `then` | آنگاه | `function` | تابع |
| `else` | در غیر این صورت | `return` | بازگردان |
| `while` | مادامی که | `repeat` | تکرار کن |
| `for` | برای | `until` | تا اینکه |
| `for all` | به ازای هر | `loop` | حلقه |
| `do` | انجام بده | `end` | پایان |
| `Require:` | ورودی: | `Ensure:` | خروجی: |

`\ElsIf` needs no entry of its own: `algpseudocode` builds it from `else` and `if`, so it
comes out as «در غیر این صورت اگر … آنگاه».

## Direction, not language

Each keyword follows the **current text direction**, not the document language, so an
algorithm inside `\begin{latin} … \end{latin}` — in an English abstract, say — is typeset
with the English keywords. The same document can carry both.

The comment marker is mirrored for the same reason: `\triangleright` points away from the
text in a right-to-left algorithm, so it becomes `\triangleleft` there.

## Usage

```latex
\usepackage{algorithm}
\usepackage{algpseudocode}
\usepackage{xepersian-algpseudocode}

\usepackage{xepersian}          % after the algorithmic family, see below
```

**Load order matters.** XePersian raises an error if the algorithmic family is loaded
after it, so `algpseudocode` and this package must come first.

For `\autoref` to name algorithms in Persian, add:

```latex
\renewcommand{\algorithmautorefname}{الگوریتم}
```

`example.tex` exercises every keyword in both directions.

## Installation

Drop `xepersian-algpseudocode.sty` next to your document, or into your local `texmf` tree
under `tex/latex/xepersian-algpseudocode/` and run `texhash`.

## Licence

LPPL 1.3c, matching XePersian.
