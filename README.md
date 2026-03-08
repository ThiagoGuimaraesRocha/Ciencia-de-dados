# Ciência de Dados — Curso

Repositório do curso de ciência de dados: ambiente Python, exercícios e anotações.

## Ambiente Python (Anaconda)

- **Ambiente:** `ciencia-dados` (Python 3.11)
- **Pacotes:** pandas, numpy, matplotlib, seaborn, scipy, scikit-learn, jupyter

### Como configurar

1. Instale o [Anaconda](https://www.anaconda.com/download) ou [Miniconda](https://docs.conda.io/en/latest/miniconda.html) se ainda não tiver.
2. Abra o **Anaconda Prompt** e execute:
   ```bash
   cd "d:\Ciencia de dados"
   conda env create -f 00-setup/environment.yml
   conda activate ciencia-dados
   ```
3. No **Cursor**: `Ctrl+Shift+P` → **Python: Select Interpreter** → escolha o Python do ambiente `ciencia-dados`.

Para mais detalhes, veja [00-setup/LEIA-ME.txt](00-setup/LEIA-ME.txt).

### Uso no dia a dia

Sempre que for estudar, ative o ambiente e use esta pasta como diretório de trabalho:

```powershell
conda activate ciencia-dados
cd "d:\Ciencia de dados"
```

## Estrutura do repositório

| Pasta | Conteúdo |
|-------|----------|
| **00-setup/** | Scripts e instruções do ambiente (`environment.yml`, LEIA-ME) |
| **01-aulas/** | Material das aulas (PDFs, links, resumos) |
| **02-exercicios/** | Exercícios propostos pelo professor; subpastas por módulo (ex.: `modulo-01/`) |
| **03-projetos/** | Projetos maiores ou trabalhos |
| **04-notas/** | Anotações e resumos em Markdown (por tópico, glossário, dúvidas) |

- **Exercícios:** um arquivo ou notebook por exercício (ex.: `ex1_pandas_basico.ipynb`) dentro da pasta do módulo.
- **Notas:** um arquivo por tópico (ex.: `pandas_dataframes.md`); use `glossario.md` e `duvidas.md` para consolidar conceitos e perguntas.

## Organizar o conhecimento

- Resumos por tópico em **04-notas/**.
- Um README por módulo em **02-exercicios/modulo-XX/** com objetivo e lista de exercícios.
- Reproduzir no código o que o professor mostrar e salvar no notebook/script correspondente.
- Anotar dúvidas em **04-notas/duvidas.md** e termos no **04-notas/glossario.md**.
