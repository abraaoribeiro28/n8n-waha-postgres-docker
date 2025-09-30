# 🚀 n8n + Waha + Redis +Postgres (Docker)

Este repositório contém um `docker-compose.yml` que sobe automaticamente um ambiente completo com:

- **Redis** – Cache e filas.  
- **Postgres** – Banco de dados para o n8n.  
- **Waha** – Conector WhatsApp para integrações.  
- **n8n** – Plataforma de automação no-code/low-code.  

---

## 📦 Serviços e Portas

| Serviço   | Imagem                         | Porta Externa | Usuário  | Senha    | Observação |
|-----------|--------------------------------|---------------|----------|----------|------------|
| Redis     | `redis:latest`                | `6379`        | default  | default  | Usado como cache/filas. |
| Postgres  | `postgres:latest`             | `5432`        | default  | default  | Banco de dados do n8n. |
| Waha      | `devlikeapro/waha:latest`     | `3000`        | —        | —        | Integração WhatsApp, conectado ao n8n. |
| n8n       | `n8nio/n8n:latest`            | `5678`        | —        | —        | Plataforma de automação. |

---

## ⚙️ Instalação
Você precisa ter o docker instalado.

1. **Clone o repositório:**
```bash
  git clone https://github.com/seu-usuario/n8n-waha-postgres-docker.git
  cd n8n-waha-postgres-docker
```
2. **Suba os containers com Docker Compose:**
```bash
  docker-compose up -d
```
3. **Verifique se os containers estão rodando:**
```bash
  docker ps
```

## 🌐 Como acessar

- **n8n:** [http://localhost:5678](http://localhost:5678)  
- **Waha (WhatsApp API):** [http://localhost:3000](http://localhost:3000)  
- **Postgres (via cliente SQL, ex.: DBeaver):**  
  - Host: `localhost`  
  - Porta: `5432`  
  - Usuário: `default`  
  - Senha: `default`  
  - Banco: `default`  
- **Redis (CLI ou client GUI):**  
  - Host: `localhost`  
  - Porta: `6379`  
  - Usuário: `default`  
  - Senha: `default`  

## 📂 Volumes Persistentes

- `pgdata` → Dados do Postgres  
- `waha_sessions` → Sessões do WhatsApp  
- `waha_media` → Arquivos de mídia do WhatsApp  
- `n8n_data` → Configurações e dados do n8n  

## 📝 Observações

- O `host.docker.internal` foi configurado para que os serviços internos consigam se comunicar entre si no host local.  
- Ajuste as variáveis de ambiente conforme sua necessidade (usuário/senha do Postgres, Redis, URLs do Waha e n8n).  
- Por padrão, o fuso horário do n8n está configurado para **America/Sao_Paulo**.  
