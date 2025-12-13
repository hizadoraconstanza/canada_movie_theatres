# Mochilão de cinema
Disciplina: Engenharia de Dados

Nome: Hizadora Constanza Medina DAmbros 

## Contexto
Contexto: Uma mochileira amante de cinema precisa escolher o destino das suas próximas férias entre uma das províncias do Canadá, considerando seu orçamento limitado e seu desejo de aproveitar as férias assistido muitos filmes.

## Hipóteses

- XXX

- XXX

## Coleta, carga e modelagem dos dados
- Coleta

Dados disponibilizado pela University of Toronto e School of Cities em dataset denominado "Movie theatres and drive-ins".

Dataset contém uma série histórica de atributos de geografia, intraestrutura e operações dos cinemas das províncias do Canadá (1996 a 2005).

- Carga dos dados

Dados extraídos do site em arquivo .csv e importados na plataforma Databricks Free Edition.

- Modelagem dos dados

Modelagem em tabela esquema flat considerando também arquitetura em medalão.

_Camada bronze_ - Tabela "canada_movie_theatre_bronze" com dados brutos.

_Camada prata_ - Tabela "cana_movie_theatre_prata" com a retirada de dados em que todos os atributos estivessem com valores ausentes (nulos).

Observação: Através da consulta aleatória por nulos em um ds atributos (num_theatres), conforme consulta acima, identificiou-se que não há instâncias para os anos de referência 2001/2002, por isso elas foram retiradas do dataset

_Camada ouro_ - Tabela "cana_movie_theatre_prata" repetindo

Características dos atributos são indicadas no catálogo de dados.

- Catálogo de dados

## Análise dos dados
- Características do dataset e atributos

Dataset possuí 99 instâncias, com 9 instâncias para cada uma das 11 províncias (em alguns casos são grupos de províncias, como xxx).

Há atributos do tipo numérico (bigint e double) e atributos do tipo categórico (string).

Visualização das primeiras e últimas linhas demostra a apresença de valores nulos.

## Solução do problema

## Conclusão
