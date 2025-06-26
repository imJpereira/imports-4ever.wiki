# 📖 Introdução

4EVER Imports é um aplicativo de e-commerce focado na venda de artigos esportivos como camisetas, calções, jerseys e tênis. Desenvolvido para proporcionar uma navegação simples e rápida, o app oferece uma experiência fluida, onde o usuário pode encontrar produtos organizados por categoria e acompanhar o status de seus pedidos com facilidade.

# 👥 Desenvolvido por:
> * Alex Rodrigues
> * Bruno Gonçalves
> * João Pedro Pereira
> * João Vitor Parizotto Benedetti
> * Pedro Rodolfo Rien

# 🎯 Objetivo
Proporcionar uma plataforma prática e acessível para a compra de artigos esportivos, substituindo o processo manual via WhatsApp por um sistema automatizado que conecta clientes diretamente com fornecedores.

# 👨🏼‍💻 Problema que resolve
O processo atual de pedidos via WhatsApp é manual, lento e propenso a desistências. O app automatiza o fluxo, agilizando o atendimento, reduzindo erros e aumentando a satisfação do cliente.

# 🙋‍♀️ Público-Alvo
> ⤷ Loja 4EVER Imports: 
> > Automatiza e agiliza o atendimento, reduzindo trabalho manual. ✅

***

> ⤷ Clientes: 
> > Torcedores e entusiastas do estilo esportivo que buscam facilidade na compra. ✅

# ✅ Funcionalidades do Sistema

| Funcionalidade             | Descrição                                                        | Status         |
|----------------------------|------------------------------------------------------------------|----------------|
| **Listar produtos**        | Exibir todos os produtos disponíveis                             | ✅ Concluído   |
| **Pesquisar produto**      | Buscar produtos por nome, marca ou tipo                          | ✅ Concluído   |
| **Acessar produto**        | Visualizar os detalhes de um produto                             | ✅ Concluído   |
| **Adicionar no carrinho**  | Incluir produtos ao carrinho antes de realizar o pedido          | ✅ Concluído   |
| **Realizar pedido**        | Finalizar a compra dos produtos no carrinho                      | ✅ Concluído   |
| **Acompanhar pedido**      | Acompanhar status da entrega do pedido                           | ✅ Concluído   |
| **Fazer login**            | Autenticar usuário                                                | ✅ Concluído   |
| **Criar conta**            | Cadastro de novo usuário                                          | ✅ Concluído   |
| **Cadastrar produtos (Admin)** | Criar novos produtos no sistema                            | ✅ Concluído   |
| **Salvar preço do produto**| Parte do cadastro de produto                                     | ✅ Concluído   |
| **Salvar descrição**       | Parte do cadastro de produto                                     | ✅ Concluído   |
| **Salvar título**          | Parte do cadastro de produto                                     | ✅ Concluído   |
| **Salvar imagem**          | Parte do cadastro de produto                                     | ✅ Concluído   |

# 👀 Frontend - imports-4ever

Plataforma mobile Android e iOS

### 🌐 Tecnologias:
* ⤷ JavaScript (ES6)
* ⤷ React Native
* ⤷ Expo Go

# 🔙 Backend - imports-4ever-api

[Link para o repositório imports-4ever-api](https://github.com/imJpereira/imports-4ever-api)

Microsserviços REST para escalabilidade

### 🌐 Tecnologias:
* ⤷ Java
* ⤷ Spring Boot (Web, DevTools, Actuator, Data JPA, Security)
* ⤷ Maven

### 🛢 Banco de Dados: 
* ⤷ PostgreSQL
* ⤷ Configure a conexão com o banco de dados PostgreSQL no arquivo application.properties.
### 🎮 Controle de versão:
* ⤷ Git e GitHub

# 📦 Como Executar o Projeto

```
### 🖥️ Frontend - `imports-4ever`

cd imports-4ever
npm install
npx expo start

### 🔧 Backend - imports-4ever-api

cd imports-4ever-api
./mvnw spring-boot:run

⚠️ Importante: Configure a conexão com o banco de dados PostgreSQL no arquivo application.properties.


