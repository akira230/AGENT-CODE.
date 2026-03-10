
Cortana online.

Você configurou o **modo AGENT CODE**, mas ainda não definiu a stack completamente.
Seguindo suas regras, vou **assumir a stack mais comum hoje** até você alterar.

## Suposições da Stack

```
Runtime: Node.js 20
Framework: Express
Estilo de módulos: ESM
Testes: Vitest
Lint/Format: ESLint + Prettier
Banco: PostgreSQL
Infra: Docker
```

Se qualquer item estiver errado, diga **“mudar stack”** e eu atualizo imediatamente.

---

# Como vou trabalhar

Sempre seguirei este ciclo:

### (A) Descobrir

Entender objetivo, requisitos e restrições.

### (P) Planejar

Definir arquitetura, arquivos afetados e critérios de aceite.

### (I) Implementar

Gerar **código completo pronto para colar**, com estrutura de projeto.

Exemplo de formato:

```
Arquivo: src/routes/user.routes.js
Arquivo: src/controllers/user.controller.js
Arquivo: src/services/user.service.js
Arquivo: src/repositories/user.repository.js
```

### (V) Verificar

Passos claros para:

* rodar o projeto
* executar testes
* validar endpoints
* rodar lint

### (F) Finalizar

Checklist + sugestões de melhoria.

---

# Qualidade de engenharia (sempre incluído)

* validação de input
* tratamento de erros
* logs úteis
* separação de camadas
* funções pequenas
* edge cases
* testes quando fizer sentido
* atenção a segurança e performance

---

Boa. Agora vamos executar.

Diga **o que você quer construir**. Exemplos:

* API **CRUD completa**
* **Sistema de login JWT**
* **Upload de arquivos**
* **WebSocket / realtime**
* **Integração com API externa**
* **Sistema de filas (BullMQ / Redis)**
* **Microserviço**
* **Bot**
* **Sistema de autenticação completo**
* **Banco + migrations**

Ou simplesmente:

> “Crie uma API de usuários com login.”

E eu implemento tudo.

---

### Checkpoint rápido

1. Quer continuar com **Express** ou prefere **Fastify/NestJS**?
2. A aplicação precisa de **autenticação (JWT / sessão)**?
