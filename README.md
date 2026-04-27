# Sistema de Gerenciamento de Veículos 

Projeto desenvolvido como desafio técnico durante processo seletivo para Engenheiro de Software Júnior na empresa Itaú Unibanco.

## 📝 Contextualização do Projeto

Este projeto é uma API REST desenvolvida em Java com Spring Boot para o controle e gerenciamento de uma frota de veículos. Ele foi estruturado para demonstrar boas práticas de desenvolvimento, incluindo arquitetura em camadas (Controller, Service, Repository, Entity), validação de dados e tratamento de exceções customizadas.

O sistema funciona como um catálogo digital de veículos, permitindo que uma organização cadastre, consulte, atualize e remova informações sobre seus ativos automotivos. 

A aplicação foi projetada para lidar com regras de negócio específicas, como a restrição de status (ex: um veículo só pode estar ATIVADO, DESATIVADO, RESERVADO ou ALUGADO) e a garantia de que não haja duplicidade de registros através da validação de campos únicos como Chassi e Placa.

## 🚀 Tecnologias Utilizadas

- **Java 17**: Versão da linguagem utilizada.
- **Spring Boot 3**: Framework base para a construção da API.
- **Spring Data JPA**: Para abstração da camada de persistência e comunicação com o banco.
- **H2 Database**: Banco de dados em memória, ideal para testes rápidos e demonstrações.
- **Lombok**: Para automação de códigos repetitivos (Getters, Setters, Construtores).
- **Jakarta Validation**: Para garantir a integridade dos dados via Bean Validation.
- **Swagger/OpenAPI**: Para documentação automática e testes dos endpoints.

## 🛠️ Configuração e Instalação

### Pré-requisitos
- JDK 17+.
- Maven 3.8+.

### Executando a Aplicação
1. Clone o repositório para sua máquina local.
2. Compile e rode o projeto utilizando o Maven:
   ```bash
   mvn spring-boot:run