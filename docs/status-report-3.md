# Cicla+ — Status Report 3

**Data de status: 16/11/2026. Período da atualização: 31/10/2026 a 16/11/2026.**

**Versão final para entrega em 16/11/2026, às 18h30 (Brasília).**

Este relatório atualiza o SR2, cujo corte foi 30/10. As evidências de setembro e outubro aparecem como histórico. ND significa informação não disponível, e não zero. O aceite formal das entregas cabe ao patrocinador.

Fechamos esta versão com as informações e evidências disponíveis. Até o fechamento, não recebemos as respostas complementares solicitadas à equipe de desenvolvimento. Por isso, mantemos as conclusões verificadas, as horas finais já informadas e as lacunas de apuração explicitadas no relatório. As ações para 17 e 18/11 continuam propostas, sem execução ou aprovação presumidas.

## 1. Referência, método e situação geral

Usamos a linha de base AV1 (Plano v7 e dicionário), o SR2 e a aula indicada. O grupo já havia confirmado M2 aprovado no escopo do plano. Em 16/11, confirmou que, desde o SR2, **não houve reunião registrada em ata/Teams, demonstração de M2 ou decisão do professor sobre prazo, escopo ou orçamento**. Mantemos 10/11 para a demonstração PSW e 30/11 para o aceite GPTI. A data de 24/11 no SR2 era um cenário proposto, não um novo prazo aprovado.

A versão atual examinada é **3430a8c**, publicada em 10/11 às 11h07 (Brasília), um commit e 49 arquivos alterados após a versão 256a8e0 do SR2. O changelog identifica a rodada como 08/11; o commit foi publicado em 10/11. Testamos uma cópia isolada, com dados fictícios, API, frontend e mock (dados simulados no JSON Server). Usamos MongoDB real 8.2.6 na porta local 27119, em vez do Docker/27018 do manual, sem alterar o produto. O banco dos testes ficou separado do banco da demonstração.

| Área | Situação e fundamento |
|---|---|
| Escopo e qualidade — vermelho | Autenticação, perfil e ranking avançaram, e 72 testes de API passaram. Persistem dois recursos do mock com 404 e cinco domínios sem endpoints Express. O resultado do confronto do app não chega ao ranking exibido. |
| Prazo — vermelho | O marco de 10/11 passou há 6 dias sem demonstração de M2, conforme confirmação do grupo. A versão atual também não permite demonstrar todos os critérios. Não há reprogramação aprovada. |
| Custo — não aferível | CR e esforço restante completos não estão disponíveis. O IDP calculável é 0,3402; IDC e ENT atuais não podem ser apurados. |
| Engajamento — amarelo | Há uma contribuição técnica identificada no período, de Patrick; falta evidência individual atual para os demais. Isso exige acompanhamento, sem presumir abandono. |
| Comunicações — vermelho | A cadência semanal/quinzenal do plano não está comprovada. O grupo confirmou ausência de atas/Teams e de decisões posteriores ao SR2. |
| Riscos — vermelho | Dos oito riscos da linha de base, cinco têm ocorrência registrada e três permanecem em aberto. Não há apuração de consumo/saldo da contingência. |

Nossa recomendação é manter M2 pendente de verificação integral. A API avançou, mas os fluxos completos do aplicativo ainda apresentam falhas.

## 2. Escopo e qualidade: comparação com o SR2

O changelog relata 72 testes em FerretDB. Nesta análise, executamos os **72 em MongoDB real: 72 passaram, zero falhas**. Build e verificação estática também passaram. O login de conta fictícia abriu o app; login incorreto e acesso ao perfil sem token retornaram 401. Testamos ainda a confirmação bilateral e pontuação diretamente na API. Esses resultados não equivalem a testar toda a EAP integrada.

| Pacotes / requisito | SR2 e mudança observada | Resultado atual e tratamento |
|---|---|---|
| 1.5.1 / API e ambiente | API iniciava; seed/manual divergiam em porta. | API iniciou. README/seed foram alinhados a 27018; encerramos essa divergência específica de Q10.  |
| 1.3.4, 1.4.1, 1.6.1–1.6.2 / perfil | Login/perfil usavam mock. | Login, cadastro e perfil agora usam API/JWT. Há integração parcial, mas o menu de Equipe continua oferecendo Passeios e Boost, contra a matriz. Pacotes completos seguem pendentes. |
| 1.4.3, 1.4.5 / REQ-03 e REQ-05 | Passeios e percursos retornavam 404. | Falha confirmada no mock entregue e nas telas. Passeios e Cronômetro continuam bloqueados. Q04/Q06 permanecem. |
| 1.4.2 / REQ-08 | Ativar Boost não priorizava o perfil. | A ativação agora fica em localStorage; a fila ainda usa a marcação do candidato no mock. A integração do efeito não foi demonstrada. Q03 permanece; sem novo crédito. |
| 1.4.4, 1.5.4 / REQ-07 | Confronto bilateral passou em seus recortes. | Os testes da API passaram e a interface preservou seus passos simulados. Isso não fecha a integração com ranking. |
| 1.4.6, 1.5.5, 1.6.3 / REQ-06 | Ranking demonstrativo passou no frontend; serviços completos de tempo/ranking faltavam. | Ranking da API existe e soma 100/25 corretamente nos testes. Porém, o app grava confrontos/pontos no mock e lê ranking da API. **Reabrimos Q07 para essa regressão; 1.4.6 deixa de ter verificação válida na versão atual.** Tempo ainda não tem serviço Express. |
| 1.5.3, 1.5.6–1.5.8 / atividades e regras | Faltavam domínios e regras. | Passeios, treinos, consultorias, tempos e percursos responderam 404 na API. O número de testes aumentou, mas a cobertura completa do dicionário não foi atingida. Q10 permanece nesse recorte. |
| 1.6.1–1.6.5, 1.4.7 e 1.7 / entrega integrada | Integração completa, roteiro e decisão não demonstrados. | Integração parcial de usuário/perfil/ranking. O grupo confirmou que não houve demonstração de M2. Permanecem pendentes a integração completa, o roteiro dos 15 casos e a decisão de aceite. |

**Regressão reproduzida (E06):** preparamos um confronto da API que deu 100 pontos à conta fictícia A. Depois, pela interface, encerramos outro confronto vitorioso. O mock recebeu 100 pontos desse segundo confronto; a tela continuou exibindo apenas os 100 do primeiro, pois consulta a API. As capturas e leituras das duas bases estão no pacote. Todos os dados desse ensaio são fictícios.

A falta de candidatos para uma conta nova, sozinha, não prova falha de Match: a conta pode não ter dados de demonstração. O problema é a migração incompleta e o roteiro que precisa preparar dados suficientes. Também não acrescentamos como requisito refresh token, recuperação de senha, upload de foto ou outros itens do backlog sem correspondência na EAP.

## 3. Cronograma, valor agregado e recursos atualizados

### 3.1 Atividades e crédito

Mantivemos a regra **0/100 por atividade**, acordada pelo grupo. As atividades com crédito são D09 (API local), G01/G02/G04/G05 (saídas documentais verificadas no SR2) e G06 (SR1), totalizando 91 h de orçamento creditado. O código novo não completa D10–D12, pois ainda faltam domínios e integração. G07 tem relatório produzido, mas conserva pendências de apuração/rastreabilidade; não recebeu crédito integral. G08 é esta rodada de controle, ainda sem fechamento de todos os critérios. O crédito depende da verificação dos critérios, mesmo quando o documento ou o código já existe.

PSW = Gabriel, Hugo e Patrick; GPTI = Rafael Voigt, Rafael Yahata, Daniel e Bernardo, conforme alocação do plano. As datas planejadas seguem as janelas individuais de um dia. Início/fim reais completos continuam ND. A execução relatada em 27/10 não foi convertida em início ou término integral de atividades.

**Atividades PSW**

| Atividade / equipe | Início/fim plano | Início/fim real | VP / VA (h) | Situação / CR / restante |
|---|---|---|---|---|
| D01 — Requisitos e critérios (13,50 h) | 04/08 / 04/08 | ND / ND | 13,50 / 0,00 | Pendente; CR ND; restante ND |
| D02 — Navegação e protótipos (13,50 h) | 18/08 / 18/08 | ND / ND | 13,50 / 0,00 | Pendente; CR ND; restante ND |
| D03 — Modelo, estados e contratos (13,50 h) | 25/08 / 25/08 | ND / ND | 13,50 / 0,00 | Pendente; CR ND; restante ND |
| D04 — Base React, rotas e componentes (13,50 h) | 01/09 / 01/09 | ND / ND | 13,50 / 0,00 | Pendente; CR ND; restante ND |
| D05 — Perfis e relacionamento (13,50 h) | 08/09 / 08/09 | ND / ND | 13,50 / 0,00 | Pendente; CR ND; restante ND |
| D06 — Atividades e tempo simulado (13,50 h) | 15/09 / 15/09 | ND / ND | 13,50 / 0,00 | Pendente; CR ND; restante ND |
| D07 — Confrontos, ranking e Boost (13,50 h) | 22/09 / 22/09 | ND / ND | 13,50 / 0,00 | Pendente; CR ND; restante ND |
| D08 — Integração e verificação de M1 (13,50 h) | 06/10 / 06/10 | ND / ND | 13,50 / 0,00 | Pendente; CR ND; restante ND |
| D09 — API Express local (13,50 h) | 13/10 / 13/10 | ND / ND | 13,50 / 13,50 | Verificada; CR ND; restante 0 h |
| D10 — MongoDB e endpoints de domínio (13,50 h) | 27/10 / 27/10 | ND / ND | 13,50 / 0,00 | Pendente; CR ND; restante ND |
| D11 — Regras e testes críticos (6,00 h) | 03/11 / 03/11 | ND / ND | 6,00 / 0,00 | Pendente; CR ND; restante ND |
| D12 — Integração, testes e demonstração M2 (6,00 h) | 10/11 / 10/11 | ND / ND | 6,00 / 0,00 | Pendente; CR ND; restante ND |

**Atividades GPTI**

| Atividade / equipe | Início/fim plano | Início/fim real | VP / VA (h) | Situação / CR / restante |
|---|---|---|---|---|
| G01 — Termo e Business Case (16,00 h) | 24/08 / 24/08 | ND / ND | 16,00 / 16,00 | Verificada; CR ND; restante 0 h |
| G02 — Stakeholders, governança e riscos (16,00 h) | 31/08 / 31/08 | ND / ND | 16,00 / 16,00 | Verificada; CR ND; restante 0 h |
| G03 — EAP e rastreabilidade (16,00 h) | 14/09 / 14/09 | ND / ND | 16,00 / 0,00 | Pendente; CR ND; restante ND |
| G04 — Cronograma, recursos e orçamento (16,00 h) | 21/09 / 21/09 | ND / ND | 16,00 / 16,00 | Verificada; CR ND; restante 0 h |
| G05 — Revisão e entrega AV1 (16,00 h) | 05/10 / 05/10 | ND / ND | 16,00 / 16,00 | Verificada; CR ND; restante 0 h |
| G06 — Status Report 1 (13,50 h) | 26/10 / 26/10 | ND / ND | 13,50 / 13,50 | Verificada; CR ND; restante 0 h |
| G07 — Status Report 2 (13,50 h) | 09/11 / 09/11 | ND / ND | 13,50 / 0,00 | Pendente; CR ND; restante ND |
| G08 — Status Report 3 (13,50 h) | 16/11 / 16/11 | ND / ND | 13,50 / 0,00 | Pendente; CR ND; restante ND |
| G09 — Encerramento e aceite (13,50 h) | 30/11 / 30/11 | ND / ND | 0,00 / 0,00 | Planejada; CR ND; restante ND |

### 3.2 Contas e limites da comparação

VP considera as janelas planejadas com data até 16/11: 147 h PSW + 120,5 h GPTI = **267,5 h**. Só G09 (13,5 h, em 30/11) fica fora. A taxa-sombra continua R$ 18,8461538/h, sem desembolso real. Mantivemos sua precisão nas contas.

| Indicador | Conta | Resultado em 16/11 |
|---|---|---|
| VP | 267,5 × taxa | R$ 5.041,35 |
| VA | 91 × taxa | R$ 1.715,00 |
| VPr | (91 − 267,5) × taxa | −R$ 3.326,35 |
| IDP | 91 ÷ 267,5 | 0,3402 |
| CR / VC / IDC | CR total incompleto; VC = VA − CR; IDC = VA ÷ CR | ND |
| EPT / ENT | EPT = esforço restante × taxa; ENT = CR + EPT | ND |

O IDP passou de 0,3982 no SR2 para **0,3402**: o planejado avançou 39 h e o orçamento creditado ficou em 91 h. Isso não significa “34,02% do aplicativo pronto”, nem prova baixo desempenho de uma pessoa. VPr está em valor orçado, não dias.

**Correção de premissa:** o SR2 já qualificava CR/IDC/ENT como provisórios. A orientação do professor informada pelo grupo autorizava previsto = gasto antes do início da documentação; não recebemos a delimitação desse período nem apontamentos completos posteriores. Não estendemos essa hipótese até 16/11. Os R$ 5.917,69 e 85,5 h restantes do SR2 são referências antigas de cenário, não valores atuais confirmados.

### Horas de desenvolvimento consideradas no fechamento

**Aceitamos as durações informadas pelos devs como verdadeiras e finais.** A consolidação considera três registros distintos:

| Integrante | Trabalho registrado | Tempo final |
|---|---|---|
| Hugo Lima | Sessão de desenvolvimento descrita no relatório de 27/10 (E03) | 2h55 |
| Patrick Cruz | Correções solicitadas pelo professor (E04) | 50 min |
| Patrick Cruz | Backend, integração parcial, testes e documentação; registro recebido em 16/11 (E08) | 2h27 |
| **Total** | Hugo: 2h55; Patrick: 3h17 | **6h12 (6,20 h)** |

As 2h27 correspondem a **147 minutos (2,45 h)**. O conteúdo é compatível com a rodada publicada em 3430a8c. A data de execução desse registro e a divisão dos tempos entre atividades não foram informadas. Por isso, o total acima reúne os apontamentos disponíveis; não representa apenas trabalho realizado entre 31/10 e 16/11.

As durações estão encerradas para este relatório. A lacuna é a cobertura do esforço total: faltam o histórico completo, as horas de outros integrantes/GPTI e a distribuição por atividade. **CR total, VC, IDC, EPT e ENT permanecem ND.** Os tempos finais não alteram o crédito 0/100, que continua dependendo da verificação da entrega.

### 3.3 Caminho crítico, marco e capacidade

A cadeia de integração continua dependente de completar endpoints (D10), regras (D11) e integração/roteiro (D12), com correções de M1 pendentes. D09 está verificada, mas isso não libera o restante automaticamente. **Sem duração restante e disponibilidade atualizadas, não há data prevista confiável pelo caminho crítico.** A previsão de 24/11 do SR2 não foi aprovada nem revalidada.

Após 10/11, o calendário original de PSW não tem novas janelas. Após a janela de 16/11, GPTI tem uma janela em 30/11, de 4 h por pessoa (16 h); o saldo da própria janela de 16/11 não foi apurado. Capacidade prevista não é disponibilidade confirmada. Restam 14 dias corridos até 30/11, mas dias de calendário não se convertem em horas de trabalho.

| Pessoa | Plano total / até o corte | Horas apontadas disponíveis | Capacidade após as últimas janelas do corte |
|---|---|---|---|
| Gabriel Cabral | 49 / 49 h | ND | PSW: 0 h no calendário original; disponibilidade ND |
| Hugo Lima | 49 / 49 h | 2h55 finais | PSW: 0 h no calendário original; disponibilidade ND |
| Patrick Cruz | 49 / 49 h | 3h17 finais: 50 min + 2h27 | PSW: 0 h no calendário original; disponibilidade ND |
| Rafael Voigt | 34 / 30,5 h | ND | 4 h previstas em 30/11; disponibilidade ND |
| Rafael Yahata | 34 / 30,5 h | ND | 4 h previstas em 30/11; disponibilidade ND |
| Daniel Dezerto | 34 / 30,5 h | ND | 4 h previstas em 30/11; disponibilidade ND |
| Bernardo Borio | 32 / 29 h | ND | 4 h previstas em 30/11; disponibilidade ND |

## 4. Partes interessadas: situação individual e ação

O plano desejava os grupos PSW/GPTI em nível Líder. Ao avaliar as pessoas, consideramos entrega relacionada às responsabilidades, comunicação e liderança. Comparamos a história de main e o período; não examinamos trabalho não publicado em outros ramos. A falta de evidência é uma lacuna a tratar, sem concluir automaticamente que alguém abandonou o trabalho.

| Pessoa / meta do plano | Evidência disponível | Situação observada e ação necessária |
|---|---|---|
| Gabriel / PSW Líder | Não identificamos commit atribuído a ele na história de main examinada. Responsável por coordenação técnica e API no plano. | Participação não demonstrada; o indicador técnico fica abaixo do esperado. Rafael Voigt deve conversar com Gabriel, confirmar impedimentos e obter uma entrega/revisão identificada até 17/11. |
| Hugo / PSW Líder | Commits 9e543e0 e merge 256a8e0 de outubro; E03 atribui a ele a sessão de 2h55. Nenhum commit novo atribuído no período. | Apoiador no histórico; liderança e atuação atual não demonstradas. Gabriel deve combinar um resultado técnico verificável e registrar revisão até 17/11. |
| Patrick / PSW Líder | Commit 3430a8c com autenticação, perfil/ranking e testes. E08 registra 2h27 finais para backend/integração; E04 registra 50 min de correções. | Apoiador comprovado na entrega atual; há iniciativa técnica. Coordenação/revisão conjunta ainda não comprovadas. Alinhar com Gabriel os contratos e os módulos restantes até 17/11. |
| Rafael Voigt / GPTI Líder | Artefatos e commits documentais de outubro; E01 mostra cobrança e confirmação de recebimento. Sem ata/registro institucional no período. | Apoio histórico; liderança atual não comprovada documentalmente. Registrar alinhamento, decisões pendentes e responsáveis no Teams até 17/11. |
| Rafael Yahata / GPTI Líder | Histórico de documentos e revisões em outubro; sem contribuição individual nova rastreada. | Apoio histórico; atuação atual não demonstrada. Atualizar cronograma/capacidade e revisar a matriz de engajamento até 17/11. |
| Daniel / GPTI Líder | Responsabilidades de qualidade/mudanças no plano; não recebemos artefato individual ou commit atribuível. | Participação individual não demonstrada. Rafael Voigt deve confirmar o trabalho e atribuir revisão de qualidade/mudanças com resultado identificado até 17/11. |
| Bernardo / GPTI Líder | Sete commits documentais no histórico, incluindo correção de referências; SRs disponíveis sem autoria individual verificável de todas as partes. | Apoio histórico; monitoramento atual por pessoa não comprovado. Consolidar horas, registros e evidências até 17/11. |

A autoria dos commits ajuda a identificar as entregas. As horas vêm dos registros finais aceitos; a liderança depende também de coordenação e participação. As mensagens verdes sem autor visível não foram atribuídas a um gerente específico. As ações da tabela são propostas para acompanhamento após este corte; sua execução ainda precisa ser registrada.

**Demais partes:** o professor atua como patrocinador e orientador; a aula é evidência de orientação, mas não de decisão de M03/aceite de M2. Rafael Voigt precisa apresentar os desvios e pedir decisão. Ciclistas/equipes eram público de referência, com demonstração condicionada a autorização; não houve evidência de autorização ou sessão externa, portanto não tratamos isso como obrigação descumprida já confirmada. A instituição permanece sem contato operacional previsto; não propomos novo contato ou implantação.

## 5. Comunicações: cada linha do plano e sua evidência

A aula pede ata/transcrição para reunião e registro verificável de mensagem. Teams é o canal recomendado. Em **24:21–24:57**, admite print em último caso, com autorização de todos os envolvidos registrada. Não recebemos essa autorização: os prints foram usados como contexto e não acompanham o pacote de envio. Mesmo autorizados, quatro recortes não comprovariam toda a cadência semanal/quinzenal.

| Comunicação prevista | Prova encontrada e resultado | Correção / dono / prazo proposto |
|---|---|---|
| Patrocinador: reunião/demonstração + registro escrito, quinzenal e nos marcos | SR2 contém recomendações, mas documento pronto não prova envio ou decisão. O grupo confirmou ausência de demonstração/decisão nova. Cumprimento não comprovado. | Rafael Voigt: apresentar situação e registrar recebimento/decisão no canal institucional em 17/11. |
| GPTI + PSW: quadro e repositório, semanal | E05 comprova uso do GitHub e um commit no período. Changelog/backlog existem; não recebemos quadro de tarefas atualizado por semana. Cumprimento parcial. | Gabriel e Rafael Voigt: relacionar tarefa, responsável, atividade e evidência num quadro/registro compartilhado até 17/11. |
| GPTI + PSW: reunião conjunta, semanal | E01–E04 indicam cobranças, envio de relatório e pedido de horas. O grupo confirmou que não houve ata/Teams desde SR2. Não comprovam reunião semanal. | Rafael Voigt: realizar alinhamento em Teams com participantes, pauta, decisão e ação; guardar ata real até 17/11. Registrar a reunião que for efetivamente realizada. |
| Público ciclista autorizado: uma demonstração com dados fictícios | Autorização e demonstração não documentadas. Item condicionado, não iniciado/comprovado. | Rafael Yahata: confirmar com o patrocinador se será aplicado até 18/11; registrar a decisão. |
| Instituição: nenhum contato operacional sem autorização | Não há contato operacional informado; manter a restrição. Não exige produzir reunião apenas para preencher evidência. | Patrocinador mantém decisão de autorização se surgir demanda. |

As ações recuperam a comunicação futura; não eliminam a lacuna histórica. O uso de GitHub, sozinho, também não comprova que todos leram decisões ou participaram de revisão.

## 6. Riscos: ocorrências, respostas e reservas

O registro atualizado acompanha o relatório em **registro-riscos-sr3.md**, como complemento de monitoramento da seção 6.3 do plano. Mantém os oito IDs e separa o evento da eficácia da resposta. Resumimos abaixo o que foi efetivamente demonstrado:

| Risco / responsável | Estado no corte | Resposta e evidência |
|---|---|---|
| RT01 — Fluxos do frontend não integram no M1 / Hugo | Ocorrido; pendente | Prevenção: contratos/roteiro. Resposta: priorizar os 15 aceites. SR2 e reteste E06 mostram Passeios e Cronômetro bloqueados. Houve correções pontuais em outubro, mas o roteiro completo continua sem passar. A contingência integral não está comprovada. Reserva nomeada: 5 h PSW; consumo ND. |
| RT02 — Regras inconsistentes / Patrick | Ocorrido; pendente | Prevenção: testes determinísticos. Resposta: corrigir e retestar. Changelog e 72 testes mostram resposta parcial na API. E06 confirmou regressão entre confronto e ranking do app e Boost ainda separado. Os testes de módulo foram eficazes no seu recorte, mas não garantiram o fluxo integrado. Reserva: 5 h PSW; consumo ND. |
| RT03 — Extensão backend excede capacidade / Rafael Voigt | Ocorrido; pendente | O marco PSW de 10/11 passou e a versão disponível ainda não permite demonstrar M2 completo. O grupo confirmou que não houve demonstração nem decisão posterior ao SR2. A resposta prevista é manter M1 e cancelar/postergar M2; M03 foi proposta, mas não aprovada. Logo, não há execução formal dessa contingência comprovada. Reserva: 2 h PSW + 3 h GPTI; consumo ND. |
| RT04 — Persistência/ambiente impede demonstração / Gabriel | Em aberto | Prevenção: configuração e seed reproduzíveis. README/seed agora usam 27018. E06 executou a API em MongoDB real, por alternativa local em 27119, e 72 testes passaram. Não ocorreu bloqueio persistente neste ensaio. A resposta prevista de demonstração sem persistência não foi acionada e não pode substituir o critério integrado de M2. Reserva: 3 h PSW; consumo ND. |
| RG01 — Requisitos/aceite mudam perto do marco / Rafael Yahata | Ocorrido; pendente | Prevenção: congelar escopo. Resposta: registrar mudança e impacto. GPS e extras M01/M02 seguem sem decisão. A exclusão de conta apareceu nesta versão, sem pacote próprio entre os 15 casos: precisa de enquadramento em M04, sem tratá-la automaticamente como entrega exigida. JWT é decisão técnica de integração, não novo caso de uso por si só. Reserva: 2 h GPTI; consumo ND. |
| RG02 — Indisponibilidade de integrante / Rafael Voigt | Em aberto | Em setembro foi relatado acesso a PC concentrado em Patrick (E01). Isso não comprova a disponibilidade atual. O gatilho do plano exige carga abaixo do previsto por duas semanas, que não pode ser conferida sem apontamentos. Ações preventivas de revisão cruzada e redistribuição não têm registro atual. Não classificamos ausência de evidência como abandono. Reserva: 2 h GPTI; consumo ND. |
| RG03 — Retrabalho documental / Bernardo | Ocorrido; pendente | Houve revisão do SR2 para corrigir links e limitar a hipótese de CR; não há reprovação formal do professor informada. O checklist e a revisão produziram correções verificáveis no artefato anterior (E07), mas faltam horas/atas para fechar a apuração. A falta de prova institucional de comunicação amplia o risco de novo retrabalho. Reserva: 2 h GPTI; consumo ND. |
| RG04 — Expectativa institucional/uso real / Daniel | Em aberto | Prevenção: registrar limites e dados fictícios. README e ensaio preservam o caráter local. Não há pedido conhecido de implantação institucional. Isso não elimina a possibilidade antes do encerramento. Não houve escalonamento ou contingência a comprovar. Reserva: 1 h GPTI; consumo ND. |

**Reserva:** a contingência inicial era 25 h (15 PSW + 10 GPTI), R$ 471,15; reserva gerencial de R$ 403,68 fora da linha de base. Consumo e saldo atuais são ND. Não podemos declarar que toda a reserva foi gasta ou que permanece intacta. O esforço de desenvolvimento não é consumo de contingência sem risco, acionamento e horas vinculados.

Os problemas identificados já estão cobertos por RT01, RT02 e RG03. Se surgir uma causa nova, ela será incluída no registro e no planejamento. Novo orçamento, marco ou escopo exige solicitação de mudança; a existência de reserva não aprova automaticamente a mudança.

## 7. Questões, mudanças e próximas ações

Q01 (perfis), Q03 (Boost), Q04/Q06 (dados), Q10 (domínios de API), Q11 (integração), Q12 (prazo), Q13 (datas/rede), Q14 (horas) e Q15 (custo não reconciliado) permanecem abertos no seu recorte. Q02/Q05 permanecem corrigidos no recorte de reciprocidade/bilateralidade já verificado; a integração continua em Q11. Q08/Q09 seguem sem fechamento do roteiro/registro de M1. Q07 foi reaberta pelo defeito confronto–ranking. A correção de porta em Q10 não fecha seus outros problemas.

**Atualização de Q14:** os registros finais aceitos somam 6h12 de desenvolvimento, incluindo as 2h27 de Patrick (E08). Bernardo mantém a consolidação. A questão permanece aberta pela cobertura incompleta do esforço total e pela ausência de distribuição por atividade; as durações informadas não dependem de nova confirmação.

**Q16 — comprovação de comunicações e engajamento:** faltam atas/canal institucional e entregas atuais por integrante; Rafael Voigt coordena a recuperação até 17/11. Afeta a rastreabilidade das decisões, o controle de recursos e a confiança da previsão.

M01 (GPS), M02 (extras de relacionamento) e M03 (reprogramação para 24/11) continuam sem decisão nova. **M04 — exclusão de conta e demais extras de perfil:** registrar para enquadramento pela equipe Dev/patrocinador; não contar como novo critério obrigatório dos 15 casos. A análise ainda não estima horas específicas desses extras, pois não há rateio. Manter o app local/fictício, sem acrescentar integração institucional ou pagamento.

| Ação | Responsável | Prazo proposto | Evidência esperada |
|---|---|---|---|
| Registrar alinhamento real e esclarecer tarefas por pessoa | Rafael Voigt e Gabriel | 17/11 | Ata/registro Teams com responsáveis e impedimentos |
| Reestimar esforço restante e capacidade, por atividade/pessoa | PSW; Bernardo consolida | 17/11 | Horas realizadas/restantes, origem e disponibilidade |
| Definir plano para corrigir confronto–ranking, dados, perfil e Boost, com prazo de conclusão; retestar após correção | Gabriel coordena PSW; Daniel verifica qualidade | Plano: 18/11 | Prazo de conclusão estimado, resultados ponta a ponta e situação dos defeitos |
| Confirmar decisão de prazo e enquadrar M01–M04 | Rafael Voigt apresenta; Dev enquadra escopo; patrocinador decide marco/orçamento | 18/11 | Pedido com justificativa, horas e impacto; decisão registrada |
| Atualizar registro de riscos e apurar reserva | Donos dos riscos; Bernardo consolida | 18/11 | Acionamentos, horas, saldo e eficácia |

**Decisões pedidas:** manter o objetivo de aceite em 30/11 apenas se a PSW demonstrar um plano viável com horas e responsáveis; ou reprogramar/reduzir uma parte da entrega mediante mudança justificada. O efeito em horas de cada alternativa ainda precisa ser estimado. Não reutilizamos as 43 h do SR2 como saldo atual. Até a decisão, os marcos originais permanecem como referência e o atraso é reportado.

## Referências e evidências

- [Plano v7](https://github.com/cruzPatrick/ciclaPlus/blob/3430a8cf9bd184977ff3a8ef3f794cbc13d82f6a/docs/plano-de-projetoV7.md), seções 5–8, e [Dicionário da EAP](https://github.com/cruzPatrick/ciclaPlus/blob/3430a8cf9bd184977ff3a8ef3f794cbc13d82f6a/docs/dicionario-eap.md).
- [Versão atual](https://github.com/cruzPatrick/ciclaPlus/tree/3430a8cf9bd184977ff3a8ef3f794cbc13d82f6a) e [comparação com a versão do SR2](https://github.com/cruzPatrick/ciclaPlus/compare/256a8e016038a129f3812bd6c35c13a7e2992b78...3430a8cf9bd184977ff3a8ef3f794cbc13d82f6a).
- E05: [Changelog](https://github.com/cruzPatrick/ciclaPlus/blob/3430a8cf9bd184977ff3a8ef3f794cbc13d82f6a/mudancas/changelog.md), rodada de 08/11, e [backlog](https://github.com/cruzPatrick/ciclaPlus/blob/3430a8cf9bd184977ff3a8ef3f794cbc13d82f6a/mudancas/backlog.md).
- [Aula do professor](https://www.youtube.com/watch?v=WvgWXgz-PeA), especialmente 11:30 (indivíduos), 17:44 (cada comunicação), 24:21 (exceção dos prints), 46:37 (riscos), 51:57 (SR3 completo) e 54:13 (mudanças).

**Pacote:** evidencias reúne fontes, capturas e testes (E01–E08). O registro de Patrick está em fontes/registro-atividades-patrick-2h27.md; o registro de riscos acompanha o relatório. Prints originais não incluídos.
