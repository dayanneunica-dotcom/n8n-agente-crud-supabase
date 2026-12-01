# Agente de IA com CRUD de produtos (n8n + Supabase)

Agente de conversa criado no n8n que **cria, lê, atualiza e deleta** produtos de uma tabela no Supabase, usando o Gemini como modelo.

## Testar o agente

Link do chat: https://marketingcopy.app.n8n.cloud/webhook/38882872-92fe-47a4-a7b2-7d7f6e1343f9/chat

Exemplos de mensagens:
- Cadastrar: "Cadastre o produto Camiseta, preço 49.90, EAN 7890000000001, estoque 10"
- Ler: "Busque o produto Camiseta"
- Atualizar: "Mude o estoque da Camiseta para 25"
- Deletar: "Exclua a Camiseta" (o agente pede confirmação com SIM antes de apagar)

## Funções do CRUD

- Criar: nó "Criar um novo produto"
- Ler: nó "Ler ou Busca produto por ID"
- Alterar: nó "Atualizar dados do Produto por ID"
- Deletar: nó "Deletar umproduto do banco de dados"

## Configuração

- Memória: Memória Simples com Context Window Length = 5 (o agente lembra só das 5 últimas interações)
- Modelo: Gemini 3.1 Flash lite
- Tabela produtos no Supabase, com as colunas: id, nome, preco, ean, estoque

## Importar no seu n8n

1. Baixe o arquivo workflow.json deste repositório.
2. No n8n, crie um workflow novo e use "Import from file".
3. Ligue as suas credenciais do Supabase e do Gemini.
4. Crie a tabela produtos no seu Supabase e troque o projeto nos 4 nós do CRUD.
