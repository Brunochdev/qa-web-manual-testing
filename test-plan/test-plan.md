# Plano de Testes — Test Plan

## Objetivo — Objective

Validar as principais funcionalidades da aplicação web SauceDemo através de testes manuais.
Validate the main functionalities of the SauceDemo web application through manual testing.

## Escopo — Scope

Funcionalidades que serão testadas:
- Login de usuário
- Visualização de produtos
- Adição de produtos ao carrinho
- Remoção de produtos do carrinho
- Processo de checkout

Features that will be tested:
- User login
- Product listing
- Add products to cart
- Remove products from cart
- Checkout process

## Ambiente de Testes — Test Environment

Aplicação: https://www.saucedemo.com  
Navegador: Google Chrome  
Sistema operacional: Windows 11  

Application: https://www.saucedemo.com  
Browser: Google Chrome  
Operating System: Windows 11

## Estratégia de Teste — Test Strategy

Os testes serão executados manualmente com base em cenários de uso da aplicação.
Serão criados casos de teste para validar os principais fluxos do sistema, incluindo login, navegação de produtos, carrinho e checkout.
Os resultados dos testes serão registrados como sucesso (pass) ou falha (fail). Bugs encontrados serão documentados separadamente.

Tests will be executed manually based on application usage scenarios.
Test cases will be created to validate the main system flows, including login, product navigation, cart, and checkout.
Test results will be recorded as pass or fail. Identified bugs will be documented separately.

## Testes Adicionais Não Incluídos — Additional Tests Not Included

Existem cenários adicionais que podem ser testados na aplicação, como:
- Validação de caracteres especiais nos campos
- Inserção de espaços antes ou depois dos valores
- Adição de múltiplos produtos ao carrinho
- Validação de limites de campos
- Testes de comportamento inesperado do usuário

Esses cenários não foram incluídos neste projeto para manter o escopo focado nos fluxos principais da aplicação.

There are additional scenarios that could be tested in the application, such as:
- Special characters validation in input fields
- Leading and trailing spaces in inputs
- Adding multiple products to the cart
- Field limit validations
- Unexpected user behavior tests

These scenarios were not included in this project to keep the scope focused on the main application flows.

## Legenda dos Resultados de Teste — Test Result Legend

🟢 PASS — Teste executado com sucesso / Test executed successfully

🟡 PARTIAL PASS — Teste parcialmente bem-sucedido / Test partially successful

🔴 FAIL — Teste falhou / Test failed