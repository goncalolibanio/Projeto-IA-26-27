# Projeto de Inteligência Artificial — 2026/2027

## 👥 Autores

- Gonçalo Libânio — 55925
- Rodrigo Rosa — 55906

## 🎯 Objetivo

Desenvolver e comparar modelos de Machine Learning capazes de
identificar pedidos de manutenção urgentes num campus, minimizando
o custo médio associado aos erros de classificação.

## 🧠 Modelos utilizados

- Decision Tree
- Random Forest
- Multi-Layer Perceptron (MLP)

## 🛠️ Tecnologias

- Python 3.12.15
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- IPyWidgets
- Jupyter Notebook

## 📂 Estrutura do projeto

```text
Projeto-IA-26-27/
├── data/
│   ├── treino.csv
│   ├── validacao.csv
│   ├── teste.csv
│   └── rotulos_teste.csv
├── main.ipynb
├── requirements.txt
└── README.md
```

## ⚙️ Instalação

Num ambiente Python dedicado, instalar as dependências:

```bash
python -m pip install -r requirements.txt
```

## 🚀 Execução

1. Abrir o ficheiro `main.ipynb` no VS Code.
2. Selecionar o ambiente Python adequado.
3. Reiniciar o kernel.
4. Executar todas as células através de **Run All**.

## 📊 Metodologia

1. Definição do agente inteligente (PEAS).
2. Auditoria, limpeza e visualização dos dados.
3. Pré-processamento.
4. Implementação das baselines.
5. Treino e comparação dos modelos.
6. Comparação dos thresholds.
7. Seleção e análise de erros.
8. Avaliação final.
9. Conclusões.

## 🔄 Reprodutibilidade

- Semente aleatória: `42`.
- Versões das bibliotecas registadas no `requirements.txt`.
- Separação original entre treino, validação e teste preservada.
- Pré-processamento integrado em pipelines.
- Avaliação final independente da seleção dos modelos.

## 🎓 Contexto académico

Trabalho desenvolvido no âmbito da unidade curricular de
Inteligência Artificial, da Licenciatura em Ciência de Dados
e Inteligência Artificial.