# Conecta Sênior — CSI990 Projeto Integrador I (2026/2)

Dupla: Bernardo Martins da Costa Silva (24.1.8110) e Túlio de Paula Santos Dias (25.2.8031).
Tema: inclusão digital e segurança on-line para pessoas idosas em João Monlevade–MG.

| Parte | Pasta | Arquivo principal | Entrega |
|---|---|---|---|
| 1. Diagnóstico do problema (20 pts) | `Parte1_Diagnostico/` | `diagnostico.tex` | 16/11/2026 |
| 2. Proposta do projeto integrador (20 pts) | `Parte2_Proposta/` | `proposta.tex` | 23/11/2026 |
| 3. Relatório final e apresentação (40 pts) | `Parte3_Relatorio_Final/` | `relatorio_final.tex`, `roteiro_pitch.tex`, `slides_pitch.tex`, `cartilha_web/index.html` | 04/12/2026 |

## O que falta preencher

Tudo que aparece **em vermelho** no PDF (`\pendente{}`, `\preencher{}`, caixas "INSERIR EVIDÊNCIA")
depende de dados reais de campo: nome da instituição parceira, respostas do questionário,
falas, fotos, resultados do pré/pós-teste. Não invente esses dados.

- Instituição parceira e responsável: edite `\parceiro` e `\responsavelparceiro` em `preambulo.tex`.
- Fotos e prints: coloque em `figuras/` e troque cada `\evidencia{...}{...}` por `\includegraphics`.
- Gráfico de resultados: troque os zeros de `\valpre`/`\valpos` em `secoes/14_resultados.tex`
  e de `\autopre`... em `slides_pitch.tex`.

## Arquivos repetidos entre as pastas

Cada pasta compila sozinha (dá para subir no Overleaf). Por isso `preambulo.tex`, `referencias.bib`
e as seções do diagnóstico (`secoes/01`–`07`, `apendices_diagnostico.tex`) existem nas três pastas,
e as seções da proposta (`08`–`12`, `apendices_proposta.tex`) nas Partes 2 e 3.
Ao corrigir algo numa parte, copie o arquivo para as partes seguintes.

## Compilar

- Overleaf ou pdfLaTeX/XeLaTeX: `pdflatex arquivo` → `bibtex arquivo` → `pdflatex arquivo` (2x).
- Tectonic: `tectonic -X compile arquivo.tex`.

## Cartilha web

`Parte3_Relatorio_Final/cartilha_web/index.html` é um arquivo único, sem dependências e sem
coleta de dados. Para publicar, suba em um repositório do GitHub e ative o GitHub Pages.
