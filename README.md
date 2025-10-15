# 🚀 Desafio DIO - Trilha .NET com Azure  
Desenvolvido como parte do curso [Trilha .NET da DIO (Digital Innovation One)](https://www.dio.me/).  
## 📌 Sobre o Desafio
Este projeto tem como objetivo colocar em prática os conhecimentos adquiridos no módulo **Nuvem com Microsoft Azure**, integrando uma aplicação Web API em .NET com os seguintes recursos da nuvem:
- App Service (hospedagem da API)
- Azure SQL Database (banco relacional)
- Azure Table Storage (armazenamento de logs)

## 🎯 Objetivo do Projeto
Criar uma **API REST para cadastro de funcionários**, com funcionalidades de CRUD e armazenamento de logs de alterações. A solução foi publicada na Azure e utiliza recursos PaaS (Platform as a Service) para escalar a aplicação com facilidade.

## 🔨 O que foi feito por mim
✔️ Finalizei os pontos de código marcados como `TODO`, implementando:
- Salvamento no banco SQL com Entity Framework Core
- Geração de logs no Azure Table Storage
- Endpoint completo com POST, PUT, DELETE e GET

✔️ Configurei o ambiente no Azure:
- Criação do App Service e publicação da API
- Provisionamento do Azure SQL Database
- Criação e conexão com o Azure Table Storage para logs

## ✅ Funcionalidades implementadas

| Verbo  | Endpoint                | Descrição                              |
|--------|-------------------------|----------------------------------------|
| GET    | `/Funcionario/{id}`     | Retorna um funcionário pelo ID         |
| POST   | `/Funcionario`          | Cria um novo funcionário               |
| PUT    | `/Funcionario/{id}`     | Atualiza os dados de um funcionário    |
| DELETE | `/Funcionario/{id}`     | Remove um funcionário do sistema       |

**📝 Todos os endpoints que alteram dados (POST, PUT, DELETE) geram logs salvos na Azure Table Storage.**

## 🔎 Exemplo de Payload
```json
{
  "nome": "Lucas Belluzi",
  "endereco": "Rua das Palmeiras, 123",
  "ramal": "1001",
  "emailProfissional": "lucas.belluzi@empresa.com",
  "departamento": "TI",
  "salario": 5500,
  "dataAdmissao": "2022-05-10T00:00:00"
}
```

## ☁️ Diagrama da Solução (fornecido pela DIO)
### 💡 Arquitetura na Nuvem:

![Diagrama da API](Imagens/diagrama_api.png)

### 💡 Modelo de dados:

![Diagrama de Dados](Imagens/diagrama_classe.png)

## 💬 Comentário Final
Este projeto me permitiu experimentar, na prática, uma solução completa de back-end rodando inteiramente na nuvem, com recursos distintos da Azure para banco de dados relacional e NoSQL, e também automatização de publicação com App Service. Uma ótima introdução ao ecossistema cloud com .NET!

---

<details> <summary>Clique para expandir a descrição completa fornecida pela DIO</summary>

# Desafio de projeto
Para este desafio, você precisará usar seus conhecimentos adquiridos no módulo de Nuvem com Microsoft Azure, da trilha .NET da DIO.

## Contexto
Você precisa construir um sistema de RH, onde para essa versão inicial do sistema o usuário poderá cadastrar os funcionários de uma empresa. Esse cadastro precisa ter um CRUD, ou seja, deverá permitir obter os registros, criar, salvar e deletar esses registros. A sua aplicação também precisa armazenar logs de toda e qualquer alteração que venha a ocorrer com um funcionário.

## Premissas
A sua aplicação deverá ser do tipo Web API, Azure Functions ou MVC, fique à vontade para implementar a solução que achar mais adequada.
A sua aplicação deverá ser implantada no Microsoft Azure, utilizando o App Service para a API, SQL Database para o banco relacional e Azure Table para armazenar os logs.
A sua classe principal, a classe Funcionario e a FuncionarioLog, deve ser a seguinte:

**Métodos esperados:**
| Verbo |	Endpoint	| Parâmetro |	Body |
|-------|-----------|-----------|-------|
| GET	| /Funcionario/{id}	| id	| N/A |
| PUT	| /Funcionario/{id}	| id	| Schema Funcionario |
| DELETE	| /Funcionario/{id}	| id	| N/A |
| POST	| /Funcionario	| N/A	| Schema Funcionario |

## Ambiente
Este é um diagrama do ambiente que deverá ser montado no Microsoft Azure, utilizando o App Service para a API, SQL Database para o banco relacional e Azure Table para armazenar os logs.

![Diagrama da API](Imagens/diagrama_api.png)

## Solução
O código está pela metade, e você deverá dar continuidade obedecendo as regras descritas acima, para que no final, tenhamos um programa funcional. Procure pela palavra comentada "TODO" no código, em seguida, implemente conforme as regras acima, incluindo a sua publicação na nuvem.
</details>
