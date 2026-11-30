# IMD1151 - Ciências de Dados (Unidade 02)

Repositório individual com as atividades práticas da segunda unidade da disciplina **IMD1151 - Ciências de Dados** (UFRN, 2026.2).

- **Aluno:** Vinícius César Neves de Brito
- **Matrícula:** 20230037143

## Estrutura do repositório

```text
CD_Atividades/
├── README.md
├── pyproject.toml
├── uv.lock
├── dados/
│   ├── california_housing.csv
│   ├── imoveis_sao_paulo.csv
│   ├── iris.csv
│   ├── mtcars.csv
│   ├── penguins.csv
│   ├── sleep.csv
│   ├── titanic.csv
│   └── tcga_brca/
│       ├── brca_hvgs_log2.parquet
│       ├── brca_pam50.csv
│       └── dicionario_marcadores.json
└── Unidade_02/
    ├── Aula_06/
    │   └── exercicio_aula06.ipynb
    ├── Aula_07/
    │   └── exercicio_aula07.ipynb
    ├── Aula_08/
    │   └── exercicio_aula08.ipynb
    ├── Aula_09/
    │   └── exercicio_aula09.ipynb
    ├── Aula_10/
    │   └── exercicio_aula10.ipynb
    └── Aula_11/
        └── exercicio_aula11.ipynb
```

## Sumário das aulas (Unidade 02)

| Aula | Tema | Notebook |
|---|---|---|
| Aula 06 | Imputação e normalização de dados (`imoveis_sao_paulo`) | [Unidade_02/Aula_06/exercicio_aula06.ipynb](Unidade_02/Aula_06/exercicio_aula06.ipynb) |
| Aula 07 | Estatística inferencial, permutação e teste *t* | [Unidade_02/Aula_07/exercicio_aula07.ipynb](Unidade_02/Aula_07/exercicio_aula07.ipynb) |
| Aula 08 | Testes paramétricos (7 casos em 5 bases) | [Unidade_02/Aula_08/exercicio_aula08.ipynb](Unidade_02/Aula_08/exercicio_aula08.ipynb) |
| Aula 09 | Testes não paramétricos (Mann-Whitney e Spearman) | [Unidade_02/Aula_09/exercicio_aula09.ipynb](Unidade_02/Aula_09/exercicio_aula09.ipynb) |
| Aula 10 | Regressão linear simples e múltipla (`california_housing`) | [Unidade_02/Aula_10/exercicio_aula10.ipynb](Unidade_02/Aula_10/exercicio_aula10.ipynb) |
| Aula 11 | Aprendizado não supervisionado e *pseudo-labeling* (`tcga_brca`) | [Unidade_02/Aula_11/exercicio_aula11.ipynb](Unidade_02/Aula_11/exercicio_aula11.ipynb) |

Cada notebook reúne o roteiro executado da aula, a interpretação logo após cada saída ou gráfico, as respostas das perguntas de revisão e os exercícios para casa.

## Como rodar os projetos

O projeto usa **Python 3.14** gerenciado pelo **[uv](https://docs.astral.sh/uv/)**.

1. Clone o repositório e entre na pasta:

```bash
git clone https://github.com/ViniDevLabs/CD_Atividades.git
cd CD_Atividades
```

2. Instale o Python 3.14 pelo `uv` (caso ainda não tenha no sistema) e sincronize as dependências do `pyproject.toml`:

```bash
uv python install 3.14
uv sync --python 3.14
```

3. Abra o JupyterLab usando o ambiente do `uv`:

```bash
uv run jupyter lab
```

Para executar um notebook direto pelo terminal:

```bash
uv run jupyter nbconvert --to notebook --execute --inplace Unidade_02/Aula_11/exercicio_aula11.ipynb
```
