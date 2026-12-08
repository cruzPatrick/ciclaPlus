# AV2 de PSW — Cicla+

Repositório cruzPatrick/ciclaPlus, branch `main`, commit `b42d749b`.

A nota do produto é a do grupo. Quem não tem commit em código da aplicação de 07/10 até 08/12 às 18:30 recebe 60% dessa nota.

| Aluno | Nota |
| --- | ---: |
| Patrick Cruz Azevedo | 65 |
| Gabriel Cabral Almeida de Carvalho | 65 |
| Hugo Lima de Almeida Antunes Aguiar | 65 |

## Nota do produto: 65/100

| Bloco | Pontos | Máximo |
|---|---|---|
| API e persistência | 14 | 25 |
| Validação | 11 | 15 |
| Autenticação JWT | 22 | 30 |
| Controle de acesso | 18 | 30 |

## Pontos e arquivos

A aplicação usa duas APIs ao mesmo tempo. Login, perfil, treinos, tempos, percursos e leitura do ranking usam a API Express. Dar Match, chat, confrontos, passeios, consultorias e equipes continuam no json-server (`src/api/client.js`, `src/api/ciclaApi.js`).

| Item | Arquivo | O que foi visto | Pontos |
|---|---|---|---|
| API Express no lugar do json-server | `backend/routes/*`, `src/api/ciclaApi.js` | Há rotas Express para match, mensagens, confrontos e boost que o front não usa. Passeios, consultorias e equipes não têm rota | 4/8 |
| Persistência | `backend/models/*`, `db.json` | O que passa pela API fica no MongoDB e sobrevive ao reinício. O restante fica no arquivo do json-server. Passeios não salva: `db.json` não tem a coleção `passeios` (404) | 7/12 |
| Front consome a API | `src/api/*` | Parte das telas | 3/5 |
| Zod no front | `src/pages/*` | Em todos os formulários | 5/5 |
| Zod no back | `backend/validators/*`, `backend/controllers/{treinos,tempos}Controller.js` | Zod em autenticação, perfil e ranking. Treinos, tempos, confrontos, mensagens e match são validados à mão | 3/7 |
| Erro de validação na resposta | `backend/middleware/validar.js` | 400 com campo e mensagem | 3/3 |
| Login, cadastro e rota | `backend/routes/auth.js`, `src/pages/{Login,Cadastro}.jsx` | Funcionam | 8/8 |
| Hash de senha | `backend/routes/auth.js` | bcrypt | 6/6 |
| Token devolvido, reenviado e apagado no logout | `src/api/{apiClient,sessao}.js` | Funciona | 8/8 |
| Renovação | `backend/routes/auth.js` | Não há rota de renovação (404). Token de 7 dias; a troca de senha devolve um token novo, mas não renova a sessão em uso | 0/8 |
| Dono vem do token e listas filtradas | `backend/middleware/usuarioAtual.js`, `src/api/ciclaApi.js` (`porConta`) | Correto na API. Nos módulos do json-server o dono vem do cliente e o filtro é feito no navegador | 5/10 |
| Sem token → 401 | `backend/routes/index.js` | 401 na API. Matches, mensagens, consultorias e confrontos do json-server respondem 200 sem token | 3/5 |
| Recurso alheio → 403/404 | `backend/controllers/*`, `backend/routes/*` | 403/404 na API. Os dados no json-server não têm proteção | 5/10 |
| Perfis com tela própria | `src/components/layout/AppLayout.jsx` | Ciclista tem Dar Match, Chat e Confrontos; Equipe não | 5/5 |

## O que foi executado

MongoDB 8 e Node 20 em containers Docker descartáveis; API Express (3000), json-server (3001) e Vite (5173). Mongoose não usa migrações. Segredo JWT gerado e limite de requisições aumentado no `.env` para os testes. O json-server declara Node 22 e rodou no Node 20. Três contas de teste.

| Execução | Resultado |
|---|---|
| Cadastro repetido / inválido / senha errada | 409 / 400 com campos / 401 |
| Login e renovação do token | 200 / 404 |
| Rotas da API sem token | 401 |
| Treino criado enviando `usuarioId` de outra pessoa | Dono é quem fez a requisição |
| Segunda conta lista, edita e exclui treino e tempo da primeira | Lista vazia / 404 / 404 |
| Terceira conta lê e envia mensagem em match alheio, desfaz match e altera confronto | 403 / 403 / 404 / 404 |
| Reinício da API e do banco | Treino e tempo mantidos |
| Leitura do json-server sem token | 200 em todas as coleções |
| Tela: login, treino em equipe (clique duplo), tempo, consultoria, mudar perfil, sair | Funciona; sem duplicação |
| Tela: Dar Match e Chat com conta nova | Nenhum candidato, mesmo havendo outras contas |
| Tela: treino individual | Funcionou só depois de o match ser criado direto pela API |
| Tela: confrontos, com match e desafio já existentes na API | Tela vazia, sem opções |
| Tela: criar passeio | Erro; a lista também não carrega |
| Tela: ranking | Vazio, porque os confrontos da tela não chegam ao MongoDB |

## Observações

- O README e `mudancas/backlog.md` informam que parte dos módulos ainda não foi migrada.
- O Boost da tela fica no `localStorage`, embora exista `POST /boost` na API.
