## DESAFIO 01 - PROJETO INTEGRADOR  

**INTEGRANTES**  
- [Alan Bruno de Melo Rosa](https://github.com/alanbrunoscience)  
- [Fernando H. Lana de Oliveira](https://github.com/loslanas)  
- [Gabriela de Andrade Leão Teixeira](https://github.com/gaba-teixeira)  
- [Isis Yume Okamoto Shimoosako](https://github.com/iyumw)  
- [João Henrique Almeida Cerqueira da Silva](https://github.com/Jhacss)  
- [Lia Noemi Matsubara](https://github.com/liamatsubara)  
- [Samuel dos Santos Francisco](https://github.com/Samuel-1210)  

---
### ESCOPO DO PROJETO  

**Nome do Projeto**: PeopleHub  

### 1. Modelo do Projeto  
Sistemas de cadastro RH  

### 2. Descrição do Projeto  
O *PeopleHub* é um sistema de gestão de Recursos Humanos focado em operações CRUD (cadastrar, listar todos, listar por ID, listar por cargo, atualizar e excluir) de dados dos colaboradores. Ele permite o gerenciamento simples e eficiente das informações dos funcionários.  

---

### 3. Tecnologias Utilizadas  
| Item                      | Tecnologia         |
|---------------------------|--------------------|
| **Servidor**              | Node.js           |
| **Linguagem de Programação** | TypeScript        |
| **Framework**             | Nest.js           |
| **ORM**                   | TypeORM           |
| **Banco de dados**        | MySQL             |

---

### 4. Diagrama Entidade-Relacionamento  
```mermaid
erDiagram
    COLABORADORES {
        BIGINT id PK
        VARCHAR cpf 
        VARCHAR nome
        DECIMAL salario 
        VARCHAR cargo 
        VARCHAR email 
        VARCHAR foto 
        VARCHAR data_nascimento 
        VARCHAR data_contratacao
        DATE(6) data 
    }
```
---

### 5. Descrição das Tabelas e seus Atributos  

**Nome do Banco de Dados**: `db_hr_system`  
**SGBD**: MySQL  

**Tabela: Colaboradores**  
| Atributo           | Tipo       | Descrição                                | Chave |
|--------------------|------------|------------------------------------------|-------|
| `id`              | BIGINT     | Identificação única do funcionário.       | PK    |
| `cpf`             | VARCHAR(14)| Identificador único no Brasil.           |       |
| `nome`            | VARCHAR(255)| Nome do funcionário.                     |       |
| `salario`         | DECIMAL(10,2)| Salário bruto do funcionário.            |       |
| `cargo`           | VARCHAR(255)| Cargo ou função na organização.          |       |
| `email`           | VARCHAR(255)| Endereço de e-mail corporativo.          |       |
| `foto`            | VARCHAR(5000)| URL da foto de perfil.                   |       |
| `data_nascimento` | VARCHAR(255)| Data de nascimento do funcionário.       |       |
| `data_contratacao`| VARCHAR(255)| Data de contratação.                     |       |
| `data`            | DATE(6)    | Data de criação do registro.             |       |

---

### 6. Diagrama de Classes
```mermaid
classDiagram
class Colaborador {
  - id : number
  - salario: number
  - nome : string
  - cpf : string
  - cargo : string
  - email : string
  - foto : string
  - data_nascimento : string
  - data_contratacao : string
  - data : Date
  + create()
  + findAll()
  + findById()
  + findByRole()
  + update()
  + delete()
}
```

### 7. Descrição das Entidades e seus Atributos  

**Classe: Colaborador**  
| Atributo          | Tipo    | Descrição                                  |
|-------------------|---------|--------------------------------------------|
| `id`             | string  | Identificação única do funcionário.         |
| `cpf`            | string  | Identificador único no Brasil.              |
| `nome`           | string  | Nome do funcionário.                        |
| `salario`        | number  | Salário bruto do funcionário.               |
| `cargo`          | string  | Cargo ou função na organização.             |
| `email`          | string  | Endereço de e-mail corporativo.             |
| `foto`           | string  | URL da foto de perfil.                      |
| `data_nascimento`| number  | Data de nascimento do funcionário.          |
| `data_contratacao`| number  | Data de contratação.                       |
| `data`           | date    | Data de criação do registro.                |

---

### São Paulo, janeiro de 2025

