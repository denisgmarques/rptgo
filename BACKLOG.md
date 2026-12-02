# Backlog

Known issues and open decisions, none scheduled yet. Behaviour was observed on 2026-11-25 at commit
`a4895bd`. When an item is picked up and needs a spec, use `/bc-harness:plan`
(see `.claude/rules/bc-harness.md`), and remove it from this file once it is done.

Commands assume a fresh build: `go build -o rptgo ./cmd/rptgo`.

| # | Item | Type | Priority |
|---|---|---|---|
| B1 | Text wrapping counts bytes instead of characters | Bug | High |
| B2 | Impossible dates are accepted and roll over | Bug | High |
| B4 | Other evaluation errors in `sort` keys are silently ignored | Decision | Medium |
| B5 | Very large sizes crash with out of memory | Bug | Low |
| B6 | `REFERENCIA.md` describes the `&` mask position backwards | Docs | Low |
| B7 | `--help` does not list `TRIADSEP` | Docs | Low |
| B8 | `SAIDA-HTML.md` does not cover `-e` | Docs | Low |
| B9 | pt-BR docs versus the English documentation rule | Decision | Low |
| B10 | Two Go files are not `gofmt` clean | Chore | Low |
| B11 | HTML output has no per-section CSS hooks | Feature | Low |

## B1. Text wrapping counts bytes instead of characters

```sh
printf 'ação ação\n' | ./rptgo -e "input s detail print s using '9' end"
printf 'São João\n'  | ./rptgo -e "input s detail print s using '2' end"
```

- **Today:** the first command prints two lines, although `ação ação` has 9 characters. The second
  splits accented letters in half and writes invalid UTF-8.
- **Expected:** the width is counted in characters and no character is split.
- **Where:** `QuebraTexto` in `internal/report/format.go`.
- **Note:** the output of existing reports with accented wrapped text will change.

## B2. Impossible dates are accepted and roll over

```sh
printf '31/02/2026\n' | ./rptgo -e 'input d [ldate] detail print d end'
```

- **Today:** prints `03/03/2026` with exit code 0.
- **Expected:** an invalid value error showing the record, as for other invalid input.
- **Where:** date parsing in `internal/report/dates.go`.

## B4. Other evaluation errors in `sort` keys are silently ignored

```sh
printf '2026-03-02\n2026-01-01\n' | ./rptgo --format csv -e 'input d [ldate] sort d substr[1-2] end'
```

- **Today:** `substr` on a date fails, the key becomes null and the run succeeds, with the records in
  input order. A wrong value type (such as `dow` on a number) stops the report, but this error does
  not.
- **To decide:** reporting every error is safer, but scripts that run today would start failing.
- **Where:** `Interp.chave` in `internal/report/interp.go`.

## B5. Very large sizes crash with out of memory

```sh
printf 'x\n' | ./rptgo -e 'input a detail print a in col 999999999999 end'
printf 'x\n' | ./rptgo -e 'input a detail print 999999999999[x] end'
printf 'x\n' | ./rptgo -e 'input a detail skip 999999999999 end'
```

- **Today:** the program dies with a Go `out of memory` trace.
- **Expected:** an error message with a documented upper limit. A column can come from the data, so
  this does not require an unusual script.

## B6. `REFERENCIA.md` describes the `&` mask position backwards

- **Today:** the mask table says `&` also applies to the `#` positions on its **left**. The program
  applies it to the positions on its **right**: `##&##` formats 7 as two blanks followed by `007`.
- **Expected:** fix the sentence and add a verified example.

## B7. `--help` does not list `TRIADSEP`

- **Today:** the program reads `TRIADSEP`, but the environment variable list in the help omits it.
- **Where:** `cmd/rptgo/ajuda.go`; the help block in `README.md` must be updated with it.

## B8. `SAIDA-HTML.md` does not cover `-e`

- **Today:** the page does not say that with `-e` the `{{Script}}` variable is empty and the default
  `{{Title}}` is `rptgo`.

## B9. pt-BR docs versus the English documentation rule

- **Today:** `.claude/rules/bc-harness.md` says existing pt-BR docs are translated to English when
  next touched. `README.md`, `REFERENCIA.md` and the example pages were edited and kept in pt-BR.
- **To decide:** translate them, or change the rule so user-facing docs stay in pt-BR.

## B10. Two Go files are not `gofmt` clean

- **Today:** `gofmt -l cmd internal` lists `internal/report/interp.go` and
  `internal/report/lexer.go`.

## B11. HTML output has no per-section CSS hooks

- **Today:** `--format html` puts each page in one `<pre>{{Text}}</pre>` block, so a template cannot
  style titles, break headers or totals differently from detail lines.
- **Idea:** keep, for each output line, the section that wrote it (`before report`, `before mes`,
  `detail`, `after mes`, `after report`, page header and footer), and emit one element per line with
  that section as a class, for example `<div class="l before_mes">`. The class name comes from the
  section and break names the script already has, so scripts do not change. The template CSS then
  decides the look (background bar, bold, size).
- **Constraints:** monospace stays the default for every line, because only the script author knows
  whether a total must align with detail columns. A template may switch a section to a proportional
  font when that section has nothing to align with. Wrapped text lines inherit the class of their
  section; `skip` blank lines keep the class of the section that wrote them.
- **Open:** a note printed inside `detail` (such as a weekend marker) shares the `detail` class, so it
  cannot be styled apart; that would need a per-`print` extra class and is out of this item.
- **Rejected:** Markdown markers in the script output (`## `, `**`). They collide with data that looks
  like Markdown, and inline markers shift column alignment.
- **Where:** line production in `internal/report/interp.go`, HTML rendering in `cmd/rptgo`.
- **First step:** try a template-only version for `examples/feriados-brasil` (frame, header, better
  monospace font) before changing the interpreter.
