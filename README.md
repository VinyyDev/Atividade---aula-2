# Sistema de Estudantes - API REST

## 📌 Descrição

Este projeto é uma API REST desenvolvida com Spring Boot para gerenciamento de cursos e estudantes.

A aplicação permite:
- Listar cursos disponíveis
- Buscar curso por ID
- Listar estudantes
- Buscar estudante por matrícula
- Calcular mensalidade com desconto
- Consultar informações do sistema

---

## 🚀 Como Executar o Projeto

### Pré-requisitos:
- Java 17 ou superior
- Maven
- IDE (IntelliJ, Eclipse ou VS Code)

### Execução pela IDE:
Execute a classe principal do projeto.

### Execução pelo terminal:

Dentro da pasta do projeto, execute:

mvn spring-boot:run

A aplicação será iniciada em:

http://localhost:8080

---

## 🔗 Endpoints Disponíveis

### 📌 Sistema

GET /api/sistema/info  
Retorna informações da aplicação.

---

### 📌 Cursos

GET /api/cursos  
Lista todos os cursos.

GET /api/cursos/{id}  
Busca curso pelo ID.

---

### 📌 Estudantes

GET /api/estudantes  
Lista todos os estudantes.

GET /api/estudantes/{id}  
Busca estudante pela matrícula.

---

### 📌 Mensalidade

GET /api/mensalidade/calcular/{valor}/{desconto}  
Calcula o valor da mensalidade aplicando desconto.

---

## 🧪 Exemplos de Uso

Informações do sistema:

http://localhost:8080/api/sistema/info

Listar cursos:

http://localhost:8080/api/cursos

Buscar curso por ID:

http://localhost:8080/api/cursos/1

Listar estudantes:

http://localhost:8080/api/estudantes

Buscar estudante por ID:

http://localhost:8080/api/estudantes/1

Calcular mensalidade:

http://localhost:8080/api/mensalidade/calcular/1000/10

---

## 👤 Autor

Nome: Vinycius elias
Matrícula (RA): 20233229