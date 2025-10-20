# Calculadora de Dados de Atletas

## 1. Descrição do Projeto

Este projeto consiste em uma aplicação JavaScript, contida no arquivo `dados-atletas.js`, que utiliza Programação Orientada a Objetos (POO) para gerenciar e exibir informações de atletas.

A aplicação define uma classe `Atleta` que armazena dados como nome, idade, peso, altura e notas. A partir desses dados, a classe é capaz de calcular e retornar a categoria do atleta, seu Índice de Massa Corporal (IMC) e a média válida de suas notas em uma competição.

## 2. Regras de Negócio

O script utiliza as seguintes regras para calcular as informações do atleta:

### a. Cálculo de Categoria (por idade)

- **Infantil:** 9 a 11 anos
- **Juvenil:** 12 e 13 anos
- **Intermediário:** 14 e 15 anos
- **Adulto:** 16 a 30 anos
- **Sem categoria:** Demais idades

### b. Cálculo de IMC

O IMC é calculado usando a fórmula padrão:
`IMC = peso / (altura * altura)`

### c. Cálculo da Média Válida (Notas)

A média das notas da competição segue a regra do projeto anterior:

1.  As cinco notas do atleta são recebidas.
2.  A nota mais alta e a nota mais baixa são descartadas.
3.  A média é calculada com base nas três notas restantes.

## 3. Como Executar

Este script foi projetado para ser executado em qualquer ambiente JavaScript moderno, como o console de um navegador web.

### Passos para Execução (via Navegador)

1.  Abra seu navegador de preferência (Google Chrome, Firefox, etc.).
2.  Abra as "Ferramentas do Desenvolvedor" (geralmente pressionando a tecla **F12** ou `Ctrl+Shift+I`).
3.  Clique na aba **"Console"**.
4.  Abra o arquivo `dados-atletas.js` em um editor de texto e copie todo o seu conteúdo.
5.  Cole o código copiado dentro do console do navegador.
6.  Pressione **Enter** para executar o script.
7.  A saída será exibida imediatamente no console.
