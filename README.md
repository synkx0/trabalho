# TrabalhoApi – API REST com .NET 8

## Estrutura do Projeto

```
TrabalhoApi/
├── Controllers/
│   ├── ProdutosController.cs
│   ├── CategoriasController.cs
│   └── ClientesController.cs
├── Data/
│   └── AppDbContext.cs
├── Models/
│   ├── Produto.cs
│   ├── Categoria.cs
│   └── Cliente.cs
├── appsettings.json
├── Program.cs
└── TrabalhoApi.csproj
```

## Passo a Passo para Rodar

### 1. Criar o repositório e clonar
```bash
# No GitHub, crie um repositório vazio e clone
git clone https://github.com/seu-usuario/seu-repo.git
cd seu-repo
```

### 2. Criar o projeto
```bash
dotnet new webapi -n TrabalhoApi
cd TrabalhoApi
```
> Substitua os arquivos gerados pelos arquivos deste projeto.

### 3. Instalar os pacotes
```bash
dotnet add package Microsoft.EntityFrameworkCore --version 8.0.0
dotnet add package Microsoft.EntityFrameworkCore.Design --version 8.0.0
dotnet add package Pomelo.EntityFrameworkCore.MySql --version 8.0.0
dotnet add package Swashbuckle.AspNetCore
```

### 4. Configurar o banco de dados
Abra o arquivo `appsettings.json` e edite a connection string:
```json
"DefaultConnection": "Server=localhost;Database=TrabalhoApiDb;User=root;Password=SuaSenhaAqui;"
```
Substitua `SuaSenhaAqui` pela senha do seu MySQL.

### 5. Instalar a ferramenta de Migrations
```bash
dotnet tool install --global dotnet-ef
# Se já instalada:
dotnet tool update --global dotnet-ef
```

### 6. Criar e aplicar a Migration
```bash
dotnet ef migrations add Inicial
dotnet ef database update
```

### 7. Rodar a API
```bash
dotnet restore
dotnet build
dotnet run
```

### 8. Acessar o Swagger
Abra no navegador:
```
http://localhost:5000/swagger
```
ou
```
https://localhost:7000/swagger
```
(a porta exata aparece no terminal ao rodar)

---

## Endpoints Disponíveis

### Produto
| Método | Rota | Retorno |
|--------|------|---------|
| GET | /api/Produtos | 200 OK |
| GET | /api/Produtos/{id} | 200 OK / 404 |
| POST | /api/Produtos | 201 Created |
| PUT | /api/Produtos/{id} | 204 No Content |
| DELETE | /api/Produtos/{id} | 204 No Content |

### Categoria
| Método | Rota | Retorno |
|--------|------|---------|
| GET | /api/Categorias | 200 OK |
| GET | /api/Categorias/{id} | 200 OK / 404 |
| POST | /api/Categorias | 201 Created |
| PUT | /api/Categorias/{id} | 204 No Content |
| DELETE | /api/Categorias/{id} | 204 No Content |

### Cliente
| Método | Rota | Retorno |
|--------|------|---------|
| GET | /api/Clientes | 200 OK |
| GET | /api/Clientes/{id} | 200 OK / 404 |
| POST | /api/Clientes | 201 Created |
| PUT | /api/Clientes/{id} | 204 No Content |
| DELETE | /api/Clientes/{id} | 204 No Content |

---

## Exemplos de JSON

### Produto – POST (201 Created)
```json
{"nome":"Teclado Mecânico","preco":199.90,"estoque":10}
```

### Categoria – POST (201 Created)
```json
{"nome":"Informática","descricao":"Itens eletrônicos de informática"}
```

### Cliente – POST (201 Created)
```json
{"nome":"João Silva","email":"joao.silva@email.com","idade":30}
```
