[1. Introdução](#1-introdução)      
&nbsp;&nbsp;[1.1. Finalidade](#11-finalidade)     
&nbsp;&nbsp;[1.2. Escopo](#12-escopo)    
&nbsp;&nbsp;[1.3. Definições, Acrônimos e Abreviações](#13-definições-acrônimos-e-abreviações)        
&nbsp;&nbsp;[1.4. Referências](#14-referências)       
[2. Funcionalidade](#2-funcionalidade)    
&nbsp;&nbsp;[2.1. Requisitos Funcionais](#21-requisitos-funcionais)    
[3. Usabilidade](#3-usabilidade)      
&nbsp;&nbsp;[3.1. Requisitos de Usabilidade](#31-requisitos-de-usabilidade)   
[4. Confiabilidade](#4-confiabilidade)     
&nbsp;&nbsp;[4.1. Requisitos de Confiabilidade](#41-requisitos-de-confiabilidade)   
[5. Desempenho](#5-desempenho)      
&nbsp;&nbsp;[5.1. Requisitos de Desempenho](#51-requisitos-de-desempenho)    
[6. Suportabilidade](#6-suportabilidade)      
&nbsp;&nbsp;[6.1. Requisitos de Suportabilidade](#61-requisitos-de-suportabilidade)       
   
----

## 1. Introdução

### 1.1 Finalidade
<p align ="justify"> Este documento tem como objetivo a identificação de requisitos não funcionais da plataforma Geekies (uma loja mobile, que vende artigos de jogos, tecnologia, séries e etc) que não são capturados diretamente pela pelos casos de uso. Entre eles requisitos não funcionais, requisitos legais e reguladores além de atributos de qualidade (usabilidade, confiabilidade, desempenho e suportabilidade).

### 1.2 Escopo
<p align ="justify"> As especificações presentes no documento estão associadas ao Geekies. Este projeto consiste na pesquisa, identificação e levantamento de requisitos da plataforma escolhida para a matéria de de IHC - Interação Humano Computador.

### 1.3 Definições, Acrônimos e Abreviações

|        | Definição |
|------------|--------|
| Geekie | Uma loja mobile que vende produtos para um nicho específico |
| UnB | Universidade de Brasília |
| FGA | Faculdade do Gama |
| UC | Casos de Uso |
| RU | Requisitos de Usabilidade |
| RC | Requisitos de Confiabilidade |
| RD | Requisitos de Desempenho |
| RS | Requisitos de Suportabilidade |

### 1.4 Referências

* [1] BARBOSA, Simone Diniz Junqueiro, SILVA, Bruno Santana da, Interação Humano-Computador, 1a. Edição, Editora Campus, 2010.

## 2. Funcionalidade

### 2.1 Requisitos Funcionais

* **UC01 Manter Usuário**: O sistema deverá permitir que o usuário se cadastre na loja
* **UC02 Fazer login**: O sistema deverá permitir que o usuário faça login
* **UC03 Visualizar Produtos**: O sistema deverá permitir que o usuário veja os produtos disponíveis na loja
* **UC04 Efetuar compras**: O sistema deverá permitir que o usuário compre artigos na loja
* **UC05 Cadastrar Produtos**: O sistema deverá permitir que o administrador cadastre produtos
* **UC06 Buscar Produto**: O sistema deverá permitir que o usuário pesquise produtos na loja

## 3. Usabilidade

### 3.1 Requisitos de Usabilidade

| Requisito | Descrição |
|-----------|--------------------------------------------------|
| RU01 | O sistema deve ser eficaz no uso, ou seja, o usuário deve conseguir atingir seus objetivos, realizar tarefas e aprender mais sobre a aplicação. |
| RU02 | O sistema deve ser eficiente no uso, ou seja, o usuário deve conseguir fazer tudo com eficiência e com uma velocidade mais rápida. |
| RU03 | O sistema deve ser seguro no uso, ou seja, deve prevenir que o usuário cometa erros e se cometerem ele tem a facilidade de recuperação ao estado anterior . |
| RU03 | O sistema deve ser útil no uso, ou seja, deve fornecer ao usuário aquilo que ele precisa, as funcionalidades que ele espera naquele contexto. |
| RU04 | O sistema deve ser memorizável, ou seja, o usuário deve ter facilidade de gravar todas etapas ao se usar uma funcionalidade e não deve ser obrigado a reaprender a usar aplicação toda vez que entrar no sistema. |
| RU05 | O sistema deve ser fácil de aprender, ou seja, o usuário deve ter facilidade de encontrar algo depois de ter usado ele pelo menos uma vez. |
| RU06 | O sistema deve ser memorizável, ou seja, o usuário deve ter facilidade de gravar todas etapas ao se usar uma funcionalidade e não deve ser obrigado a reaprender a usar aplicação toda vez que entrar no sistema. |

## 4. Confiabilidade

### 4.1 Requisitos de Confiabilidade

| Requisito | Descrição |
|-----------|--------------------------------------------------|
| RC01 | O sistema deve assegurar a privacidade dos dados dos usuários. |

## 5. Desempenho

### 5.1 Requisitos de Desempenho

| Requisito | Descrição |
|-----------|--------------------------------------------------|
| RD01 | O sistema deve ter o tempo de resposta de 1 segundo às operações do cliente  |
| RD02| O sistema deve garantir que cada página da aplicação seja carregada em 3 segundos|


## 6. Suportabilidade
### 6.1 Requisitos de Suportabilidade

| Requisito | Descrição |
|-----------|--------------------------------------------------|
| RS01 | O sistema deverá operar em iOS (a partir da versão 9.0) e Android por meio de um aplicativo |