# O que é o DAP?

O DAP é uma convenção feita para padronizar as API's do Dispo, tanto as chamadas quanto para as implementações.

<a href="https://developers.google.com/search/docs/crawling-indexing/url-structure?hl=en&visit_id=638247219391604556-2913092254&rd=1">Padrão de URL usado</a>

**Wiki do DAP para fazer uma chamada de API**

<a href="https://github.com/Dispo-Empresa/Dispo-Client/wiki/DAP-%E2%80%90-Dispo-Api-Patter">DAP no REACT</a>

# Construindo um Controller

Os controllers devem ser feitos na pasta Controllers dentro do projeto da API do Dispo

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/a465d95b-79ed-491c-8f80-e66b52cfb252" width="300px" />

Botão direito na pasta `Controllers > Add > Class > API Controller - Empty`

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/6c4306d8-b72e-46af-ba34-1130b63f2878" width="600px" />

A rota do controller deve ter o final com o nome do controller em minúsculo

**Exemplo:** O nome do controller é **TesteController**, a rota fica **[Route("/api/v1/teste")]**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/8924dad9-8372-4705-8e88-232f0da63060" width="350px" />

## Resposta

### Objeto de retorno da API

**ResponseModelBuilder**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/96d984b3-a104-4732-8cc2-74124c78fa57" width="400px" />

### Exemplo de resposta:

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/04ac18c7-aac9-4b2d-acfd-ef934df4d955" width="700px" />

## Parâmetros

Nesse caso a rota ficaria:

**Rota do controller: `/api/v1/teste/`**

### Exemplo de GET com apenas 1 parâmetro:

**Rota: `/api/v1/teste/1`**

<img src="https://github.com/Dispo-Empresa/Dispo-Service/assets/70355394/567ea3e3-8aeb-4a94-a01e-88fd6ee4fe19" width="300px" />

### Exemplo de GET com dois ou mais parâmetros:

**Rota: `/api/v1/teste/id=1&outroParametro=valorAqui`**

<img src="https://github.com/Dispo-Empresa/Dispo-Service/assets/70355394/21326fe4-6655-4a62-ad4b-d48d825d60d7" width="300px" />

### Exemplo de POST

**OBS:** o parâmetro deve ter o [FromBody] para a api identificar que ele vai vir do body e não de outro lugar, como na rota ou algo do tipo

<img src="https://github.com/Dispo-Empresa/Dispo-Service/assets/70355394/d4a5b407-a6a6-4808-afa9-16b4b71ef4d5" width="400px" />

### Model/Dto para transição de dados entre React - API

O nome das propriedades do model/dto devem ser igual ao nome das propriedades de transição do react, ou usar a o atributo **[JsonPropertyName("NomeCustomizado")]**, segue:

<img src="https://github.com/Dispo-Empresa/Dispo-Service/assets/70355394/71fd5824-a096-4ef3-bfc4-9d47d76d3afc" width="400px" />

<a href="https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/customize-properties?pivots=dotnet-7-0">Documentação JsonProperty 1</a>

<a href="https://www.newtonsoft.com/json/help/html/jsonpropertyname.htm">Documentação JsonProperty 2</a>

**Dto de exemplo:**

**REACT**

<img src="https://github.com/Dispo-Empresa/Dispo-Service/assets/70355394/2e43f394-1705-4073-8d3c-e4beaa2fc0dc" width="300px" />

**.NET**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/1b6ad31f-fc9d-462b-bbcd-5c5d6a10efe5" width="300px" />

## Annotations usadas

As "annotations" para API são usadas para fornecer informações adicionais e metadados sobre os tipos, membros e parâmetros em uma API. Elas são usadas para documentar e descrever aspectos importantes da API, como a semântica, restrições, comportamento esperado, validação e outras informações relevantes para os desenvolvedores que irão consumir a API.

<img src="https://github.com/Dispo-Empresa/Dispo-Service/assets/70355394/fdab2607-64e7-415d-9a79-aed4b2ef7285" width="400px" />

# API Async