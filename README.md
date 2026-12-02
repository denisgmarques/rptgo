# rptgo

**Dados em arquivos de texto, relatórios de verdade.** Descreva num script curto como os dados
devem ser ordenados, agrupados e totalizados, e o `rptgo` entrega o relatório: texto paginado
para impressora, **PDF com logo e layout**, CSV ou JSON, a partir da mesma definição.

![Demonstração: um curl à BrasilAPI, o script .rp e o relatório de feriados gerado pelo rptgo](docs/images/demo.gif)

O exemplo [Feriados do ano](examples/feriados-brasil/README.md): um `curl`, o script e o relatório. A fatura em PDF está no exemplo [Fatura em HTML/PDF](examples/invoice-html/README.md).

**Documentação:** [Referência da linguagem](REFERENCIA.md) · [Exemplos](#exemplos) · [Converter formatos](#converter-entre-texto-csv-e-json) · [Saída HTML e caixas](SAIDA-HTML.md)

## Para que serve

Você tem dados em arquivos de texto: um arquivo separado por delimitador, o CSV exportado do
Excel, um JSON, a saída de outro programa ou de uma consulta ao banco. Com o `rptgo` dá para:

- **gerar um relatório** com layout: colunas alinhadas, cabeçalho e rodapé por página, **várias
  quebras em cascata** (grupo, subgrupo, item) e **totais, contagens e médias em cada nível**, o que
  é trabalhoso de escrever à mão em código;
- **[converter o formato](#converter-entre-texto-csv-e-json)** dos dados entre texto delimitado, CSV
  e JSON, escolhendo os tipos e a ordem, sem layout nenhum.

Nos dois casos um script curto descreve os dados, numa linguagem declarativa de relatórios (seções
`input`, `sort`, `before`, `after`, `detail`). Ele fica num arquivo `.rp` ou vai na própria linha de
comando, com `-e`.

```
 fontes de dados          script .rp ou -e                      saídas
 ┌────────────────────┐   ┌────────────────────┐
 │ texto com |        │   │ input   (colunas)  │ ──────────▶  CSV / JSON (só os dados)
 │ CSV (do Excel)     │──▶│ sort    (ordem)    │
 │ JSON               │   ├────────────────────┤ ──────────▶  texto paginado (matricial)
 └────────────────────┘   │ before / after     │ ─▶ template ▶  PDF / HTML com logo e caixas
                          │ detail  (layout)   │
                          └────────────────────┘
```

- **Várias fontes, um mesmo script:** texto com `|` (ou o `separator` do script), CSV com
  aspas e qualquer delimitador, inclusive o do Excel brasileiro (`;` e decimal com vírgula), e
  JSON (`--input`). O `input` do script diz o tipo de cada coluna, então datas, números e
  `bool` seguem as mesmas regras em qualquer fonte.
- **Conversão sem layout:** `--format csv|json` usa só o `input` e o `sort`; o texto delimitado sai
  como um CSV com outro delimitador e sem cabeçalho.
- **Layout para impressão:** as seções `before`/`after`/`detail` geram o relatório paginado e o PDF
  (`--format text|html`).
- **Quebras em cascata e funções de agregação:** `before`/`after` em cada nível do `sort`, com `count`,
  `total`, `avg`, `min` e `max`, inclusive filtrados (`total(salary where active)`).
- **Layout em colunas:** `print ... in col N using 'máscara'`, datas, moldes numéricos,
  texto quebrado por largura e caixas desenhadas com `+---+` (`--box`).
- **PDF sem sair do terminal:** `--format html` junta o relatório a um template com logo e
  variáveis; o navegador imprime em PDF.
- **Um binário só**, em Go, sem dependências.

## Converter entre texto, CSV e JSON

Sem layout nenhum, o `rptgo` converte os dados de um formato para outro. O script continua
obrigatório, mas só precisa da lista de colunas:

<!-- file: examples/conversao-formatos/colunas.rp -->
```text
/* Conversao entre formatos: so a lista de colunas, sem layout. */
input
   id       [numeric],
   nome     [string],
   cidade   [string],
   cadastro [ldate],
   ativo    [bool],
   limite   [float]
end
```

| Conversão | Comando |
|---|---|
| texto delimitado → CSV | `./rptgo --format csv colunas.rp clientes.txt` |
| texto delimitado → JSON | `./rptgo --format json colunas.rp clientes.txt` |
| CSV → JSON | `./rptgo --input csv --format json colunas.rp clientes.csv` |
| JSON → CSV | `./rptgo --input json --format csv colunas.rp clientes.json` |
| JSON → texto delimitado | `./rptgo --input json --format csv --csv-delimiter '\|' --csv-no-header colunas.rp clientes.json` |

Para dispensar o arquivo `.rp`, passe o script no próprio comando com `-e` (ou `--script`):

<!-- run -->
```sh
./rptgo --input json --format csv -e 'input nome, limite [float] sort limite desc end' \
  examples/conversao-formatos/clientes.json
```
<!-- expect -->
```text
nome,limite
Ana Souza,1500.5
Bruno Lima,-250
Carla Dias,
```

Os tipos, os cabeçalhos, a escolha de colunas, a ordenação e a codificação estão em
[Converter entre texto delimitado, CSV e JSON](examples/conversao-formatos/README.md).

## Linha de comando

```sh
go build -o rptgo ./cmd/rptgo     # um binário estático, sem dependências
./rptgo [opções] script.rp [dados.txt | -]
./rptgo [opções] -e 'SCRIPT' [dados.txt | -]
```

Sem o arquivo de dados (ou com `-`), lê da entrada padrão. Todas as opções estão na ajuda:

<!-- run -->
```sh
./rptgo --help
```
<!-- expect -->
```text
Uso: rptgo [OPÇÃO]... SCRIPT.rp [ENTRADA.txt | -]
     rptgo [OPÇÃO]... -e 'SCRIPT' [ENTRADA.txt | -]

Executa um script de relatório (.rp) sobre um arquivo de dados (texto com campos separados
por '|', CSV ou JSON) e escreve o relatório paginado, PDF/HTML, CSV ou JSON.
Sem ENTRADA.txt, ou com '-', lê os dados da entrada padrão.

Opções:
  -e, --script TEXTO             o script inteiro na linha de comando, no lugar de SCRIPT.rp;
                                 o texto é UTF-8 e não é afetado por --encoding
  -o, --saida, --output ARQUIVO  grava no ARQUIVO em vez da saída padrão
      --format FORMATO           formato da saída: text (padrão), csv, json ou html;
                                 csv, json e html não combinam com --form-feed
      --encoding CODIFICAÇÃO     do arquivo .rp, dos dados e da saída: utf-8 (padrão),
                                 latin-1 ou cp850
      --header MODO              1ª linha dos dados é cabeçalho: auto (padrão),
                                 sim ou nao
      --form-feed                separa páginas com \f em vez de completar com linhas
                                 em branco até o 'length' do script
      --newline MODO             fim de linha: auto (padrão), lf ou crlf
      --box                      troca caixas ASCII (+---+ e |) por caracteres de desenho
                                 de linha; com --format text (utf-8 ou cp850) ou html
      --strict                   comentários /* */ abrem e fecham na mesma linha; com
                                 'before report', o 'header' não roda na 1ª página
                                 e 'today' imprime o ano com 2 dígitos

Fonte dos dados (padrão: texto com campos separados por '|', ou pelo 'separator' do script):
      --input FONTE              delimited (padrão), csv ou json. csv lê aspas do RFC 4180;
                                 json lê um array de objetos (ou um objeto por linha) e liga
                                 cada coluna do input à chave de mesmo nome
      --input-delimiter CARACTERE  delimitador do CSV de entrada: ; , | tab ou auto (padrão: detecta
                                 pelo número de colunas do input; aspas são sempre aceitas)
      --input-decimal CARACTERE  separador decimal dos números na entrada: . (padrão), , ou auto
                                 (com , lê 1.250,50 e R$ 1.250,50 como 1250.50; auto escolhe pelos
                                 valores; em JSON vale só para valores entre aspas);
                                 CSV do Excel brasileiro: --input csv --input-decimal auto
                                 --encoding latin-1

Opções de --format csv (padrão: RFC 4180, vírgula, aspas só quando necessárias):
      --csv-delimiter CARACTERE  delimitador dos campos: ; | tab ... (padrão: vírgula)
      --csv-quote MODO           minimal (padrão), strings (todo texto e o cabeçalho entre
                                 aspas) ou all (todos os campos)
      --csv-decimal CARACTERE    separador decimal dos números: . (padrão) ou ,
      --csv-no-header            não escreve a linha de cabeçalho

Opções de --format html (a saída é sempre UTF-8, sem linhas em branco de preenchimento):
      --template ARQUIVO         modelo HTML (padrão: folhas A4 embutidas)
      --var NOME=VALOR           define {{NOME}} no modelo; pode repetir
      --logo ARQUIVO             imagem (png, jpg, gif, svg, webp) em {{Logo}}
      --title TEXTO              {{Title}} (padrão: nome do script; com -e, rptgo)
      --lines N                  linhas de texto por página (padrão: length - margens
                                 superior e inferior do script)
  Modelo: {{#Pages}}...{{/Pages}} repete por página. Variáveis: Title, Script, Date, Time,
  Columns, PageCount, Logo, as de --var e, dentro do bloco, PageNumber e Text.

Outras opções:
  -r, --check                    só verifica a sintaxe do script, sem gerar relatório
  -h, --help                     mostra esta ajuda e sai

Variáveis de ambiente: DATEFMT, CENTURY_CUTOFF, TIMEFMT, WIDTH, PAGELN, SEPARATOR,
RADIXSEP, CURRSYM e RPT_NOW (fixa o relógio, ex.: 2026-11-24 17:47).

Código de saída: 0 sucesso; 1 erro no script, nos dados ou de E/S; 2 uso inválido.

Exemplos:
  rptgo relatorio.rp dados.txt > relatorio.txt
  rptgo --format json relatorio.rp dados.txt
  cat dados.txt | rptgo -o saida.txt relatorio.rp -
  rptgo --format csv --csv-delimiter ';' --csv-quote strings --csv-decimal ',' relatorio.rp dados.txt
  rptgo --format html --box --template modelo.html --logo logo.svg relatorio.rp dados.txt > saida.html
  rptgo --input csv --format json -e 'input nome, idade [numeric] end' dados.csv
```

## Exemplos

Cada exemplo é uma página com o **script**, os **dados**, o **comando** e o **resultado**, e todos são
conferidos por testes. Os arquivos ficam em [`examples/`](examples/).

| Exemplo | O que mostra |
|---|---|
| [Vendas por região e mês](examples/relatorio-vendas-regiao/README.md) | quebra em dois níveis com chave calculada; a mesma venda em texto, CSV, JSON e CSV do Excel; exportar para CSV/JSON; desempenho das fontes |
| [Folha de pagamento por departamento](examples/payroll-by-department/README.md) | `if` com coluna `bool`, `where` nas funções de agregação, PDF |
| [Pedidos de compra](examples/purchase-orders/README.md) | cliente > pedido > itens com subtotais, marcas condicionais e PDF com paginação |
| [Fatura com logo e caixas](examples/invoice-html/README.md) | `--box`, template HTML, logo e variáveis, PDF |
| [Feriados do ano, com um curl](examples/feriados-brasil/README.md) | o JSON de uma API vira o relatório, numa linha |
| [Estoque por categoria e subcategoria](examples/relatorio-estoque-categoria/README.md) | duas quebras com `count`, `total` e `avg` |
| [Cadastro de clientes](examples/cadastro-clientes/README.md) | datas, `bool` e nulos; saída em CSV e JSON |
| [Contas a receber](examples/invoice-aging/README.md) | aritmética de datas e faixas de atraso |
| [Conversão de formatos](examples/conversao-formatos/README.md) | texto delimitado, CSV e JSON, de um para outro, sem layout |

## Estrutura

```
cmd/rptgo/          interface de linha de comando (entrada, saídas, ajuda)
internal/report/    interpretador: léxico, parser, tipos, execução, máscaras, datas
examples/           um exemplo por pasta, cada um com a sua página (README.md)
REFERENCIA.md       referência da linguagem, com exemplos conferidos por testes
SAIDA-HTML.md       saída HTML/PDF: modelo, variáveis, logo e caixas
scripts/            render-readme-images.sh e render-readme-demo.py geram as imagens e o GIF (docs/images)
```

## Aviso legal

Este é um projeto de código aberto, independente e experimental, criado estritamente para fins
educacionais, de pesquisa e de preservação histórica.

* **Implementação independente:** este software contém código original, escrito de forma
  independente a partir de análise "gray-box" de manuais legados dos anos 1990, para estudo e
  interoperabilidade.
* **Sem ativos proprietários:** nenhum código-fonte proprietário, binário ou documentação protegida
  por direitos autorais de qualquer fornecedor de software de terceiros está incluído neste
  repositório. Todos os nomes de produtos ou extensões de arquivo mencionados pertencem aos seus
  respectivos proprietários e são citados somente para identificação técnica.

## Disclaimer

This is an independent, experimental open-source project created strictly for educational,
research, and historical preservation purposes.

* **Independent Implementation:** This software contains original code written independently based
  on gray-box analysis of 1990s legacy manuals for study and interoperability.
* **No Proprietary Assets:** No proprietary source code, binaries, or copyrighted documentation from
  any third-party software vendor are included in this repository. All product names or file
  extensions mentioned belong to their respective owners and are referenced solely for technical
  identification.

## Licença

[MIT](LICENSE).
