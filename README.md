# 🏢 REST API PHP - Cargos e Funcionários

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-005571?style=for-the-badge&logo=json&logoColor=white)
![CSV](https://img.shields.io/badge/CSV-107C10?style=for-the-badge&logo=microsoftexcel&logoColor=white)

Este é um projeto de bimestre desenvolvido para o meu curso técnico. O objetivo principal foi criar uma **REST API** simples, organizada e funcional em **PHP puro** para gerenciar Cargos e Funcionários de uma empresa. O destaque do projeto vai para a funcionalidade especial de importação em massa de dados via **arquivos CSV**.

## 🚀 Funcionalidades

- **CRUD de Cargos:** Operações completas de Criar, Ler, Atualizar e Deletar.
- **CRUD de Funcionários:** Operações completas de Criar, Ler, Atualizar e Deletar.
- **Importação em Massa (CSV):** Possibilidade de cadastrar múltiplos Cargos ou Funcionários de uma só vez enviando um arquivo `.csv`.
- **Rotas Personalizadas:** Roteamento configurado sem frameworks externos, utilizando uma classe própria (`Router.php`).

## 🛣️ Endpoints da API

Aqui estão as rotas disponíveis na aplicação:

### Cargos
| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/cargos` | Lista todos os cargos |
| `GET` | `/cargos/{id}` | Busca um cargo específico pelo ID |
| `POST` | `/cargos` | Cria um novo cargo |
| `PUT` | `/cargos/{id}` | Atualiza os dados de um cargo |
| `DELETE`| `/cargos/{id}` | Remove um cargo do sistema |
| `POST` | `/cargos/csv` | Cadastra cargos em massa enviando arquivo CSV |

### Funcionários
| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/funcionarios` | Lista todos os funcionários |
| `GET` | `/funcionarios/{id}`| Busca um funcionário específico pelo ID |
| `POST` | `/funcionarios` | Cria um novo funcionário |
| `PUT` | `/funcionarios/{id}`| Atualiza os dados de um funcionário |
| `DELETE`| `/funcionarios/{id}`| Remove um funcionário do sistema |
| `POST` | `/funcionarios/csv` | Cadastra funcionários em massa enviando arquivo CSV |

## 🛠️ Tecnologias Utilizadas

- **PHP** (Back-end e Lógica da API)
- **MySQL** (Banco de Dados)
- **Manipulação de Arquivos (CSV)**
- Padrão estrutural em camadas (`/controle` e `/modelo`)
- **HTAccess** para URLs amigáveis

## 📂 Estrutura do Projeto

- `index.php`: Arquivo principal, instancia e define todas as rotas da API.
- `/controle/`: Diretório contendo os arquivos de controle responsáveis pela execução de cada rota específica.
- `/modelo/`: Arquivos relacionados à estrutura de dados, conexão com o Banco de Dados (`Banco.php`) e o próprio Roteador (`Router.php`).
- `/docs/`: Documentações e arquivos adicionais do projeto.

## ⚙️ Como rodar o projeto localmente

1. Clone este repositório na sua máquina:
```bash
git clone https://github.com/SamiLM4/API-REST-PHP-CSV.git
```
2. Mova a pasta do projeto para o diretório de execução do seu servidor local (ex: `htdocs` no XAMPP ou `www` no WAMP).
3. Importe o banco de dados (se houver algum arquivo `.sql` na pasta `/docs` ou raiz).
4. Inicie o Apache e o MySQL no seu servidor local.
5. Teste as rotas usando ferramentas como **Postman** ou **Insomnia** (Ex: `http://localhost/sua-pasta/cargos`).

---
Feito com 💡 e muito café durante as aulas do curso técnico!
