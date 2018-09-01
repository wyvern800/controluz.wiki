![](https://i.imgur.com/USZkCSl.jpg)

# 1. Introdução

## 1.1. Propósito do Documento
Este documento contém a especificação de requisitos para o funcionamento de um projeto de automação de luzes a partir de acionamento sonoro.

## 1.2. Escopo do Projeto
O projeto tem como objetivo auxiliar na interação com a lâmpada, como: acender e apagar.

## 1.3. Definições e Abreviações
As definições utilizadas neste documento serão abordadas posteriormente no glossário.
Abreviações:
   * RF: Requisito Funcional.
   * RNF: Requisito Não Funcional.

## 1.4. Visão Geral do Documento
Este documento apresenta uma descrição geral do projeto, e logo em seguida descreve suas
funcionalidades especificando as entradas e saídas para todos os Requisitos Funcionais e Não Funcionais descrevendo cada um deles.

# 2. Descrição Geral

## 2.1. Funções do Projeto
Gerenciamento do acionamento da lâmpada a partir de acionamento sonoro: acender e apagar.

## 2.2. Restrições Gerais
O projeto não permitirá que seja efetuado acionamento com qualquer outro som que não seja o planejado.
 
# 3. Requisitos

## 3.1 Requisitos Funcionais
### 3.1.1 Acionamento
**Descrição:** O projeto deve acionar a lâmpada.  
**Entrada:** Detecção sonora.  
**Processo:** Detecta e interpreta o som de acionamento.  
**Saída:** Lâmpada aciona com sucesso.  

## 3.2 Requisitos Não Funcionais
### 3.2.1 Software
O compilador utilizado será o Arduino IDE mais recente
### 3.2.2 Linguagem de programação
A programação do projeto será produzida em Java que será o código principal de acionamento ao detectar o som, e Kotlin que será responsável pelo acionamento pelo smartphone.
### 3.2.3 