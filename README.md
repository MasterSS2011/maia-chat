# Maia Chat - Worker de IA

Worker Cloudflare que roda a **Maia**, assistente virtual do site Master.

> O nome Maia foi inspirado em "Master Assistente de Inteligência Artificial", mas usado como nome próprio.

## Como fazer o deploy

### Opção A — Via GitHub (recomendado, igual ao site)

1. Cria um novo repositório no GitHub chamado `maia-chat`
2. Clone no GitHub Desktop
3. Copia TODOS os arquivos desta pasta pra lá
4. Commit → Push
5. No Cloudflare → Workers & Pages → Create → Import a repository → seleciona `maia-chat`
6. Configurações:
   - Project name: `maia-chat`
   - Build command: (vazio)
   - Deploy command: `npx wrangler deploy` (padrão)
7. Deploy

### Opção B — Via terminal (mais rápido, mas exige Node.js instalado)

```bash
cd maia-chat
npm install
npx wrangler login    # abre navegador pra autorizar
npx wrangler deploy
```

## Como testar depois do deploy

Depois de subir, o Worker vai estar em:
```
https://maia-chat.mastercompany2011.workers.dev/chat
```

Testa com curl:
```bash
curl -X POST https://maia-chat.mastercompany2011.workers.dev/chat \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"O que é CFTV forense?"}],"lang":"pt"}'
```

## Estrutura de pastas

```
maia-chat/
├── src/
│   └── index.js       # Código do Worker
├── wrangler.toml      # Configuração Cloudflare
├── package.json       # Dependências
├── .gitignore
└── README.md
```
