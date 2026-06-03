# Pré-processamento de Textos em Português para NLP

## Descrição

Este projeto realiza o pré-processamento de conjuntos de dados textuais em português utilizando técnicas de **Lematização (Lemmatization)** e **Stemming**. O objetivo é normalizar os textos para aplicações de Processamento de Linguagem Natural (NLP), Machine Learning e Análise de Sentimentos.

Foram utilizados dois conjuntos de dados:

* **ToxData.csv** → Processado com Lematização.
* **LiData.csv** → Processado com Stemming.

---

## Tecnologias Utilizadas

* Python 3.x
* Pandas
* SpaCy
* NLTK
* Regex (re)

---

## Instalação

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio
```

### 2. Instale as dependências

```bash
pip install pandas spacy nltk
```

### 3. Baixe o modelo de português do SpaCy

```bash
python -m spacy download pt_core_news_sm
```

---

## Estrutura do Projeto

```text
.
├── ToxData.csv
├── LiData.csv
├── TOX_processado.csv
├── LI_processado.csv
├── preprocess_lemma.py
├── preprocess_stem.py
└── README.md
```

---

## Pré-processamento por Lematização

O script de lematização realiza:

1. Conversão para letras minúsculas.
2. Remoção de caracteres especiais.
3. Tokenização utilizando SpaCy.
4. Remoção de stopwords.
5. Conversão das palavras para seus respectivos lemas.

### Entrada

Arquivo:

```text
ToxData.csv
```

Coluna processada:

```text
FRASE
```

### Saída

```text
TOX_processado.csv
```

---

## Pré-processamento por Stemming

O script de stemming realiza:

1. Conversão para letras minúsculas.
2. Remoção de caracteres especiais.
3. Tokenização utilizando SpaCy.
4. Remoção de stopwords.
5. Aplicação do algoritmo RSLP Stemmer do NLTK.

### Entrada

Arquivo:

```text
LiData.csv
```

Coluna processada:

```text
Frase
```

### Saída

```text
LI_processado.csv
```

---

## Exemplo

### Texto Original

```text
Os alunos estavam estudando programação em Python.
```

### Após Lematização

```text
aluno estudar programação python
```

### Após Stemming

```text
alun estud program python
```

---

## Aplicações

Este pré-processamento pode ser utilizado em:

* Classificação de textos
* Análise de sentimentos
* Detecção de discurso tóxico
* Sistemas de recomendação
* Mineração de textos
* Modelos de Machine Learning para NLP

---

## Autor

Desenvolvido por Louzada Silva.
