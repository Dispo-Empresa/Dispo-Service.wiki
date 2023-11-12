# O que é o Entity Framework?

O Entity Framework é uma tecnologia de mapeamento objeto-relacional (ORM) desenvolvida pela Microsoft. Em termos simples, ele é uma ferramenta que permite que você trabalhe com bancos de dados relacionais usando objetos em vez de escrever consultas SQL diretamente.

Normalmente, ao trabalhar com bancos de dados, você precisa escrever consultas SQL para buscar, inserir, atualizar ou excluir dados. Com o Entity Framework, você pode criar classes em seu código que representam tabelas do banco de dados, e o framework se encarrega de traduzir suas operações em código para consultas SQL. Isso torna o processo de interação com o banco de dados mais fácil e eficiente.

Além disso, o Entity Framework também oferece recursos avançados, como suporte a relacionamentos entre tabelas, controle de transações e criação automática do esquema do banco de dados com base nas suas classes.

Em resumo, o Entity Framework simplifica o acesso e a manipulação de dados em um banco de dados relacional, permitindo que você trabalhe com objetos em vez de escrever SQL manualmente.

<a href="https://www.entityframeworktutorial.net/efcore/entity-framework-core.aspx">Documentação oficial do EF Core com as relações, explicações e etc.</a>

## Como criar/atualizar o banco de dados após o clone do projeto:

**Defina o projeto Dispo.API como startup project**

<img src="https://github.com/Dispo-Empresa/Dispo-Service/assets/70355394/ff27e947-a472-4e8a-856a-8307ea35db70" width="400px" />

**Abra um console no projeto:**

<img src="https://github.com/Dispo-Empresa/Dispo-Service/assets/70355394/9120622e-90a3-4c29-bc67-dd08ac5f3b49" width="500px" />

**Digite o seguinte comando:** `Update-Database -Context DispoContext -Project Dispo.Infrastructure`

<img src="https://github.com/Dispo-Empresa/Dispo-Service/assets/70355394/94906a01-ace9-4ba5-b2f6-3df3fdd4d6da" width="500px" />

Dessa forma o banco de dados vai ser criado/atualizado no **Sql Server Management Studio**

# Consultas com EF Core

## Como fazer consultas por query

https://www.entityframeworktutorial.net/efcore/raw-sql-queries-in-ef-core.aspx#:~:text=Entity%20Framework%20Core%20provides%20the,SchoolContext()%3B%20var%20students%20%3D%20context.