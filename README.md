# Transmaris Backend - Spring Boot

Backend Java Spring Boot para o aplicativo Transmaris, que permite turistas estrangeiros fazer pagamentos Pix com conversão de moeda automática, cálculo de impostos e validação de geolocalização.

## 🚀 Tecnologias

- **Java 17**
- **Spring Boot 3.2**
- **Spring Security + JWT**
- **PostgreSQL**
- **Redis** (sessões e cache)
- **Docker & Docker Compose**
- **GitHub Actions** (CI/CD)
- **JUnit 5 + Mockito** (testes)

## 📋 Pré-requisitos

- Java 17+
- Maven 3.9+
- Docker & Docker Compose
- PostgreSQL 15 (ou via Docker)

## 🏗️ Arquitetura

```
presentation/
  └─ controller/          # REST Controllers
application/
  ├─ service/            # Lógica de aplicação
  └─ dto/                # Data Transfer Objects
domain/
  ├─ entity/             # Entidades JPA
  └─ service/            # Serviços de domínio
infrastructure/
  ├─ repository/         # Repositórios JPA
  ├─ config/             # Configurações Spring
  └─ security/           # Segurança (JWT, etc)
```

## 🔧 Desenvolvimento Local

### 1. Iniciar Backend com Docker

```bash
docker-compose up -d
```

Isso inicia:
- PostgreSQL na porta 5432
- Redis na porta 6379
- Backend na porta 8080

### 2. Acessar Swagger

```
http://localhost:8080/swagger-ui.html
```

### 3. Executar Testes

```bash
mvn test
```

### 4. Gerar Relatório de Cobertura

```bash
mvn jacoco:report
open target/site/jacoco/index.html
```

## 📚 Endpoints Principais

### Autenticação

```
POST   /api/auth/login              # Login
POST   /api/auth/register           # Registrar
POST   /api/auth/refresh            # Renovar token
POST   /api/auth/logout             # Logout
```

### Pagamentos

```
POST   /api/payments/process        # Processar pagamento
GET    /api/payments/history        # Histórico
GET    /api/payments/{id}           # Detalhes
POST   /api/payments/{id}/cancel    # Cancelar
POST   /api/payments/validate-location  # Validar localização
```

## 🔐 Segurança

- **Autenticação**: JWT com expiração 24h
- **Refresh Token**: 7 dias
- **Criptografia**: BCrypt para senhas
- **HTTPS**: Obrigatório em produção
- **CORS**: Configurado para frontend

## 📊 Banco de Dados

### Tabelas Principais

- `users` - Usuários do sistema
- `transactions` - Histórico de transações
- `audit_logs` - Logs de auditoria

### Migrations

```bash
# Criar schema
mvn spring-boot:run

# Aplicar migrations automáticas (Flyway/Liquibase)
```

## 🧪 Testes

### Executar Testes

```bash
# Todos os testes
mvn test

# Teste específico
mvn test -Dtest=AuthServiceTest

# Com cobertura
mvn test jacoco:report
```

### Cobertura Esperada

- **Mínimo**: 80%
- **Target**: 85%+

## 🚢 Deploy

### Build JAR

```bash
mvn clean package
```

### Docker Build

```bash
docker build -t transmaris-backend:latest .
```

### Deploy em Produção

```bash
# Usando docker-compose
docker-compose -f docker-compose.prod.yml up -d

# Ou em Kubernetes
kubectl apply -f k8s/
```

## 📝 Variáveis de Ambiente

```bash
# Database
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/transmaris
SPRING_DATASOURCE_USERNAME=transmaris
SPRING_DATASOURCE_PASSWORD=transmaris123

# JWT
JWT_SECRET=your-secret-key-change-in-production
JWT_EXPIRATION=86400000

# Redis
SPRING_REDIS_HOST=localhost
SPRING_REDIS_PORT=6379

# Server
SERVER_PORT=8080
SPRING_PROFILES_ACTIVE=dev
```

## 🐛 Troubleshooting

### Erro: Connection refused

```bash
# Verificar se PostgreSQL está rodando
docker ps | grep postgres

# Reiniciar
docker-compose restart postgres
```

### Erro: Port already in use

```bash
# Mudar porta em docker-compose.yml
ports:
  - "8081:8080"
```

### Erro: JWT token invalid

```bash
# Verificar JWT_SECRET em application.yml
# Deve ser consistente entre frontend e backend
```

## 📖 Documentação

- [Spring Boot Docs](https://spring.io/projects/spring-boot)
- [Spring Security](https://spring.io/projects/spring-security)
- [JWT.io](https://jwt.io)

## 👥 Contribuindo

1. Fork o repositório
2. Crie uma branch (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT.

---

**Desenvolvido com ❤️ para Transmaris**
