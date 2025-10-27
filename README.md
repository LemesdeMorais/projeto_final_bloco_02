#  Farmabala — Sistema de Farmácia

Bem-vindo ao **Farmabala**, o sistema mais rápido do Brasil para gestão de farmácias!  
Um projeto desenvolvido em **Spring Boot + MySQL + HTML + CSS + JavaScript puro**, com CRUD completo de **Categorias** e **Produtos**.

---

## 🚀 Tecnologias Utilizadas

### 🔧 Backend
- **Java 17+**
- **Spring Boot 3.x**
- **Spring Data JPA**
- **MySQL**
- **Hibernate**
- **Jakarta Validation**
- **Maven**

### 💻 Frontend
- **HTML5**
- **CSS3**
- **JavaScript (Fetch API)**
- **Responsivo e leve**

---

## 🗂️ Estrutura de Pastas

```
farmabala/
│
├── src/
│   ├── main/
│   │   ├── java/com/generation/farmacia/
│   │   │   ├── controller/
│   │   │   ├── model/
│   │   │   ├── repository/
│   │   │   └── FarmaciaApplication.java
│   │   └── resources/
│   │       ├── application.properties
│   │       └── static/
│   │           ├── index.html
│   │           └── style.css
│   └── test/
│
└── README.md
```

---

## ⚙️ Configuração do Backend

### 🧩 `application.properties`
```properties
spring.application.name=farmacia

spring.jpa.hibernate.ddl-auto=update
spring.datasource.url=jdbc:mysql://localhost/db_farmacia?createDatabaseIfNotExist=true&serverTimezone=America/Sao_Paulo&useSSL=false
spring.datasource.username=root
spring.datasource.password=root
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.show-sql=true
spring.jpa.open-in-view=true

spring.jackson.date-format=yyyy-MM-dd HH:mm:ss
spring.jackson.time-zone=America/Sao_Paulo
spring.jackson.serialization.write-dates-as-timestamps=false
```

---

## 📦 Endpoints da API

### 🧱 Categorias

| Método | Endpoint | Descrição |
|:--:|:--|:--|
| `GET` | `/categorias` | Lista todas as categorias |
| `GET` | `/categorias/{id}` | Busca por ID |
| `GET` | `/categorias/tipo/{tipo}` | Busca por tipo (contém) |
| `POST` | `/categorias` | Cria nova categoria |
| `PUT` | `/categorias/{id}` | Atualiza categoria existente |
| `DELETE` | `/categorias/{id}` | Exclui categoria |

📦 **Exemplo JSON POST**
```json
{
  "tipo": "Medicamentos"
}
```

---

### 💊 Produtos

| Método | Endpoint | Descrição |
|:--:|:--|:--|
| `GET` | `/produtos` | Lista todos os produtos |
| `GET` | `/produtos/{id}` | Busca por ID |
| `GET` | `/produtos/nome/{nome}` | Busca por nome (contém) |
| `GET` | `/produtos/categoria/{id}` | Busca por categoria |
| `POST` | `/produtos` | Cadastra novo produto |
| `PUT` | `/produtos/{id}` | Atualiza produto |
| `DELETE` | `/produtos/{id}` | Exclui produto |

📦 **Exemplo JSON POST**
```json
{
  "nome": "Paracetamol 500mg",
  "preco": 12.90,
  "foto": "https://img.exemplo.com/paracetamol.png",
  "estoque": 100,
  "categoria": { "id": 1 }
}
```

---

## 🌐 Frontend

Abra o arquivo `index.html` em um navegador.  
Na parte superior, informe a **Base URL da API** (exemplo: `http://localhost:8080`) e clique em **Salvar**.  

Em seguida, use as abas:
- 🧱 **Categorias** → CRUD completo.
- 💊 **Produtos** → CRUD com busca por nome ou categoria.

---

## 🧠 Dica de Desenvolvimento

Durante o desenvolvimento:
```bash
mvn spring-boot:run
```

O backend rodará em:  
👉 `http://localhost:8080`

E o frontend pode ser aberto diretamente no navegador (`index.html`).

---

## 🧩 Implementações Futuras

🔐 **Segurança e Autenticação**
- Sistema de login com Spring Security
- Cadastro de usuários (admin e operador)
- Tokens JWT para autenticação segura

💼 **Módulo Financeiro**
- Controle de vendas e estoque
- Relatórios de movimentações e lucros
- Geração de notas fiscais e recibos

👨‍⚕️ **Módulo de Atendimento**
- Cadastro de clientes e prescrições
- Histórico de compras e medicamentos

---

## 👩‍💻 Créditos

Desenvolvido por **Rafaela Lemes**  
💬 “A cura mais rápida do BR!”

---

## 🏁 Licença
Este projeto é de uso livre para fins educacionais e de portfólio.

