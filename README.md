# venule-snippets

Snippets for [Venule](https://github.com/venule-editor/venule): type a short word, press `Tab`, and fill in the gaps.

```sh
ven plugin add venule-editor/venule-plugin-snippets
```

`Tab` goes to the next gap and `Shift Tab` back. The list opens while you type, and `:snippets` shows every snippet for the file on screen with what it is for.

| Files | Words |
| --- | --- |
| PHP | `if` `ife` `fore` `forek` `for` `while` `switch` `match` `try` `fn` `fun` `pub` `pro` `pri` `pubs` `con` `class` `doc` `var` `test` `it` `desc` `bef` `exp` |
| Blade | `if` `ife` `fore` `forelse` `auth` `sec` `php` `ec` `com` |
| HTML, Blade, Vue, Svelte | `a` `img` `ul` `btn` `inp` `html` |
| JavaScript, TypeScript | `if` `ife` `forof` `for` `while` `switch` `try` `fun` `af` `cf` `imp` `exp` `class` `cl` `desc` `it` `bef` |
| TypeScript | `int` `type` `enum` |
| Python | `if` `ife` `for` `while` `with` `try` `def` `met` `init` `class` `data` `main` `test` `fix` |
| Go | `if` `ife` `err` `for` `forr` `switch` `fun` `met` `str` `int` `test` `run` |
| Rust | `if` `ifl` `for` `match` `fn` `pfn` `str` `enum` `impl` `der` `test` `tests` |
| Shell | `bash` `if` `ife` `for` `while` `case` `fun` |

PHP and Blade work best together with [venule-plugin-php](https://github.com/venule-editor/venule-plugin-php).

## Your own

`:mysnippets` opens your own file for the language. Yours win over the ones here with the same word. [Snippets](https://github.com/venule-editor/venule/blob/main/docs/plugins.md#snippets) says what they can do.

## Work on it

```sh
ven plugin add ~/code/venule-plugin-snippets     # links your folder
ven plugin test ~/code/venule-plugin-snippets    # runs its tests
```
