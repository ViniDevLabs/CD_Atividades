# IMD1151 - Ciências de Dados (Unidade 02)

Repositório individual com as atividades práticas da segunda unidade da disciplina **IMD1151 - Ciências de Dados** (UFRN, 2026.2).

- **Aluno:** Vinícius César Neves de Brito
- **Matrícula:** 20230037143

## Estrutura do repositório

```text
CD_Atividades/
├── README.md
├── pyproject.toml
└── uv.lock
```

## Sumário das aulas (Unidade 02)

As aulas e exercícios práticos da Unidade 02 serão adicionados abaixo conforme o avanço da disciplina.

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
uv run jupyter nbconvert --to notebook --execute --inplace Unidade_02/Aula_06/exercicio_aula06.ipynb
```
