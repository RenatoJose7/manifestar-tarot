# Manifestar Tarot

Site para escolher uma leitura de tarot, preencher as informações que ela exige e reservar um horário. Antes de enviar o pedido, a pessoa pode revisar o formato, o agendamento e o valor com desconto.

> **Pedidos em modo de teste.** A API valida os campos e devolve um resumo com o estado `teste_sem_pagamento_real`. O [código atual](backend/src/controllers/pedidos.controller.js) não grava esse pedido no banco nem efetua uma cobrança.

## O que já funciona

- Catálogo com detalhes de cada leitura e campos específicos para o formulário.
- Cadastro e login pelo Supabase.
- Consulta de disponibilidade e pré-reserva de horário pela API.
- Validação de cupom e envio do pedido com os dados do atendimento e o consentimento.

## Como é feito

| Parte | Tecnologia |
|---|---|
| Páginas e formulários | HTML, CSS e JavaScript em [frontend](frontend) |
| API | Node.js e Express em [backend/src](backend/src) |
| Conta e perfil | Supabase Auth e PostgreSQL, com [migrações](supabase/migrations) |

O [servidor](backend/src/server.js) separa a consulta ao catálogo da criação do pedido. Com o identificador de uma leitura, é possível consultar os campos exigidos antes de preencher o formulário.

| Rota | Para que serve |
|---|---|
| `GET /leituras` | Lista as leituras disponíveis |
| `GET /leituras/:id/campos` | Informa o que perguntar para uma leitura específica |
| `GET /agendamentos/disponibilidade` | Consulta horários |
| `POST /agendamentos/pre-reserva` | Solicita uma reserva temporária |
| `POST /cupons/validar` | Verifica um cupom |
| `POST /pedidos` | Valida os dados e devolve o pedido de teste |

## Rodar

Use Node.js, npm e Python 3. No primeiro terminal, a partir da raiz, inicie a API.

```bash
cd backend
npm ci
npm run dev
```

Em outro terminal, também na raiz, sirva apenas a pasta do site.

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory frontend
```

Abra <http://127.0.0.1:8000>. Para testar o cadastro, confira a [configuração do cliente](frontend/js/supabase-config.js) e use um projeto de teste do Supabase com as migrações aplicadas.

## Conferir

```bash
curl http://localhost:3000/
curl http://localhost:3000/leituras
curl -i -X POST http://localhost:3000/pedidos -H 'Content-Type: application/json' -d '{}'
```

A primeira chamada deve responder `API funcionando`. A segunda deve listar o catálogo. A última envia um pedido vazio de propósito e deve retornar `400` com a indicação dos campos obrigatórios.

As próximas etapas estão no [plano de ação](docs/plano-acao.md).

[Renato José](https://github.com/RenatoJose7) · [Mireva Design & Sistemas](https://mirevadesign.com.br/)
