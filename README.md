# Desafio Java com Spring Data JPA

Este projeto faz parte de um **desafio prático em Java** cujo objetivo é consolidar conhecimentos em **persistência de dados**, **modelagem de entidades**, **relacionamentos JPA** e **consultas JPQL**, utilizando **Spring Boot**, **Spring Data JPA** e **PostgreSQL**.

A aplicação é executada em **linha de comando**, oferecendo um menu interativo para cadastro, listagem e busca de dados, simulando cenários reais de integração com banco de dados.

---

## 🚀 Tecnologias utilizadas

- Java 17+
- Spring Boot
- Spring Data JPA
- Hibernate
- PostgreSQL
- Maven
- JPQL
- IntelliJ IDEA

---

## 🎯 Objetivos do projeto

- Criar um projeto Java com Spring Boot
- Configurar conexão com PostgreSQL
- Mapear entidades com JPA
- Trabalhar com relacionamentos entre tabelas
- Utilizar Enum em entidades
- Criar consultas personalizadas com JPQL
- Persistir e recuperar dados do banco
- Consolidar conceitos de ORM

---

## 🧩 Funcionalidades

- Cadastro de entidades
- Listagem de dados persistidos
- Busca de registros por diferentes critérios
- Consultas JPQL
- Menu interativo em linha de comando

---

## ⚙️ Configuração do banco de dados

No arquivo `application.properties`, configure os dados de conexão:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/seu_banco
spring.datasource.username=postgres
spring.datasource.password=senha

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

> 💡 Recomenda-se o uso de **variáveis de ambiente** para usuário e senha em projetos reais.

---

## ▶️ Como executar o projeto

1. Clone este repositório
2. Configure o banco de dados PostgreSQL
3. Ajuste o `application.properties`
4. Execute a classe principal da aplicação
5. Utilize o menu exibido no terminal

---

## 📌 Observações

Este projeto tem caráter **educacional** e foi desenvolvido como parte de um desafio para reforçar conceitos de persistência com JPA.

Sinta-se à vontade para expandir o projeto com novas funcionalidades, consultas ou melhorias na modelagem.

---

## 📖 Aprendizado contínuo

A prática é fundamental para dominar persistência de dados. Explore, experimente e evolua o projeto conforme seu aprendizado!
