# TGI

Repositório de acompanhamento do Trabalho de Graduação Interdisciplinar (TGI).

## Status atual

_(atualizar conforme o trabalho evolui)_

- [ ] Definição do tema e escopo
- [ ] Revisão bibliográfica
- [ ] Coleta/preparação de dados
- [ ] Análises e experimentos
- [ ] Escrita da monografia

## Estrutura do repositório

```
.
├── Código/
│   ├── gee_tipologia_original.ipynb       # script GEE original de tipologia urbana (referência, não editar)
│   ├── lcz_sp_v1_quarteiroes.ipynb        # LCZ 1–10 (BSF/altura) por quarteirão IBGE
│   └── lcz_sp_v2_pixel.ipynb              # LCZ 1–10 pixel a pixel, sem quarteirões
├── data/
│   ├── raw/        # dados brutos (não versionados, ver .gitignore)
│   └── processed/  # dados processados/derivados
├── figures/        # gráficos e imagens gerados
├── writing/        # texto da monografia (LaTeX)
└── requirements.txt
```

`lcz_sp_v1_quarteiroes.ipynb` e `lcz_sp_v2_pixel.ipynb` fazem a mesma classificação LCZ a partir de BSF e altura média, mas com simbologias diferentes: a v1 agrega por quarteirão (tesselação IBGE) e a v2 classifica pixel a pixel, sem usar quarteirões.

A pasta `Dados/` (dados brutos de apoio, ex. faces de logradouro do IBGE) não é versionada aqui por tamanho — ver `.gitignore`.

Por ora, só esses 3 scripts de `Código/` estão versionados aqui; outros notebooks e scripts de trabalho (análises em andamento, comparações, utilitários) ficam só localmente, fora do repositório.

## Documento de texto

O texto de trabalho (relatórios de achados, rascunhos das seções) **não fica neste repositório** — fica em um Google Doc separado, no Google Drive:
[documento de texto do TGI](https://docs.google.com/document/d/1Su1yLkNLJKH4SMilnj-e-AVoUzqtn47fojAVt08A10U/edit).
Esse link é a única forma de acessá-lo; é preciso ter permissão de compartilhamento no Google Docs (ver tutorial de acesso). Arquivos `.docx` não são versionados aqui.

## Ambiente

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Compilando o texto

```bash
cd writing
latexmk -pdf main.tex
```
