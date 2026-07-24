# 🩺 Pulso Ético

> Uma plataforma inteligente para promover saúde mental, ética e conformidade com a **NR-1**, auxiliando empresas na identificação precoce de riscos psicossociais e na prevenção do burnout.

---

## 📖 Sobre o projeto

O **Pulso Ético** é uma plataforma desenvolvida para auxiliar empresas a monitorarem o bem-estar de seus colaboradores de forma ética, privada e preventiva.

Com a atualização da **NR-1**, que passou a considerar riscos psicossociais como parte da gestão de Segurança e Saúde no Trabalho (SST), muitas empresas precisam de ferramentas capazes de acompanhar esses indicadores de maneira contínua.

Nossa solução reúne dados comportamentais, registros de ponto, check-ins emocionais e denúncias para gerar análises inteligentes sobre o ambiente de trabalho, permitindo ações preventivas antes que problemas maiores aconteçam.

---

# 🎯 Objetivos

- Promover ambientes de trabalho mais saudáveis;
- Auxiliar empresas na adequação à NR-1;
- Detectar precocemente riscos psicossociais;
- Incentivar uma cultura organizacional ética;
- Fornecer indicadores para tomada de decisão.

---

# ✨ Funcionalidades

## 👤 Funcionários

- Cadastro e autenticação
- Perfil do colaborador
- Registro de ponto
- Check-in diário de humor
- Histórico emocional

## 🏢 Empresas

- Cadastro de empresas
- Gestão de colaboradores
- Gestão de setores
- Gestão de cargos

## 📊 Dashboard

- Indicadores de saúde organizacional
- Níveis de risco
- Estatísticas dos colaboradores
- Métricas por setor

## ⚠️ Avaliação de Risco

- Cálculo automático do risco psicossocial
- Identificação de padrões
- Classificação por níveis de risco

## 💡 Recomendações

- Sugestões automáticas
- Ações preventivas
- Boas práticas organizacionais

## 📢 Canal de Denúncias

- Registro de denúncias
- Ambiente seguro
- Armazenamento protegido

---

# 🏗️ Arquitetura

O projeto é dividido em diferentes aplicações que trabalham em conjunto.

```
                 Frontend
                     │
         ┌───────────┴───────────┐
         │                       │
   Backend Principal       IA / Recomendações
         │
   PostgreSQL
```

Cada backend possui uma responsabilidade específica, tornando a arquitetura mais organizada e escalável.

---

# 💻 Tecnologias

## Frontend

- Flutter
- Dart

## Backend

- Java 21
- Spring Boot
- Spring Security
- JWT
- Spring Data JPA
- Maven

## Banco de Dados

- PostgreSQL

## Documentação

- Swagger / OpenAPI

## Ferramentas

- Git
- GitHub
- Figma
- Docker

---

# 🔒 Segurança

O projeto utiliza diversos mecanismos para garantir a segurança das informações:

- Autenticação JWT
- Spring Security
- Controle de acesso por permissões
- Criptografia de senhas
- Proteção das rotas da API

---

# 📊 Fluxo da aplicação

1. O colaborador realiza login.
2. Registra seu ponto.
3. Faz um check-in emocional.
4. O backend processa os dados.
5. O sistema calcula o nível de risco.
6. O dashboard é atualizado.
7. Recomendações são geradas automaticamente para a empresa.

---

# 📖 Documentação da API

```
https://pulsoetico.onrender.com/swagger-ui/index.html#/
```

---

# 📄 Licença

Este projeto foi desenvolvido para fins acadêmicos e de competição.
