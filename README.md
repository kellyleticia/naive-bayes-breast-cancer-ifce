# Diagnóstico de Câncer de Mama com Naive Bayes

Trabalho final da disciplina de Probabilidade e Estatística — Engenharia da Computação, IFCE.

O projeto treina um classificador Gaussian Naive Bayes para distinguir tumores benignos de malignos com base no dataset *Breast Cancer Wisconsin Diagnostic*.

## Resultados

| Métrica | Valor |
|---|---|
| Acurácia | 94,74% |
| Precisão | 95,83% |
| Recall | 95,83% |
| F1-Score | 95,83% |
| Cross-validation (10-fold) | 95,08% ± 3,40% |

## Estrutura

```
├── breast_cancer_naive_bayes.ipynb  # análise exploratória + treinamento
├── requirements.txt
└── README.md
```

## Como rodar

**1. Clone o repositório e crie o ambiente virtual:**
```bash
git clone https://github.com/kellyleticia/naive-bayes-breast-cancer-ifce.git
cd naive-bayes-breast-cancer-ifce
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**2. Execute o notebook** `breast_cancer_naive_bayes.ipynb`.

## Dataset

[Breast Cancer Wisconsin Diagnostic Dataset](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic) — 569 amostras, 30 variáveis preditoras, sem valores faltantes.

## Tecnologias

Python · Scikit-learn · Pandas · NumPy · Matplotlib · Seaborn 
