# Biblioteca — servidor MCP

Servidor MCP remoto, somente leitura, com o acervo e o grafo da Biblioteca
(133 itens, 452 ligações). Transporte Streamable HTTP (POST JSON-RPC 2.0),
sem estado e sem chave. Compatível com clientes MCP da era `initialize`
(2025-*) e da era stateless (`server/discover`, 2026-07-28).

Ferramentas: `visao_geral`, `buscar_itens`, `ler_item`, `vizinhos`,
`caminho_entre` — respostas com fonte e citação (arquivo, seção e linhas).

## Publicar (gratuito, Cloudflare Workers)

Pré-requisito: conta gratuita na Cloudflare (sem cartão), criada pelo dono.

```bash
cd biblioteca-mcp
npx wrangler login
npx wrangler deploy
```

O deploy imprime o endereço `https://biblioteca-mcp.<subdomínio>.workers.dev`.
O endpoint MCP é esse endereço + `/mcp`. Depois, preencher `MCP_URL` em
`index.html` da Biblioteca com esse endereço e republicar a página.

Plano gratuito: 100 mil requisições/dia; acima disso o serviço pausa até o
dia seguinte, sem cobrança.

## Testar

```bash
node test/teste.mjs
```

## Dados

`acervo.json` é o acervo limpo extraído da página (itens, ligações e fontes).
`src/dados.js` é o mesmo conteúdo embutido no servidor.
