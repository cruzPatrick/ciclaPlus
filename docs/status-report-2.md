# Cicla+ — Status Report 2

**Data de status: 30/10/2026. Período coberto: 11/10/2026 a 30/10/2026.**

Revisão documental em 02/11/2026, sem ampliar o corte. A consulta ao GitHub confirmou que a versão mais recente continua sendo a mesma examinada abaixo.

Continuação do SR1, cujo corte foi 10/10. Os indicadores são acumulados desde o início planejado: PSW em 04/08 e GPTI em 24/08. Não incluímos execução posterior ao corte. O limite de 02/11/2026 informado pelo professor foi respeitado.

Este relatório apresenta nossa verificação do escopo, a comparação com o plano e as decisões que pedimos ao patrocinador. O esforço restante é estimado e a disponibilidade individual ainda não foi confirmada. As limitações das horas estão na seção 5 e em Q14. Nenhum pacote foi marcado como formalmente aceito.

## 1. Referência e condições da análise

Usamos o plano v7, a EAP, o dicionário, o orçamento da AV1 e o SR1. O grupo confirmou que M2 está aprovado como descrito no plano e que não houve mudanças aprovadas. Por isso, mantivemos **10/11 para a demonstração PSW e 30/11 para o aceite GPTI**. Os documentos antigos ainda chamam M2 de condicionado; registramos aqui a confirmação do grupo, sem inventar data, ata ou ID de aprovação e sem alterar a linha de base.

A versão examinada é o commit **256a8e0**, de 28/10, disponível no corte. Instalamos uma cópia isolada, executamos o frontend e a API e usamos contas fictícias. O frontend passou no build e na verificação estática. A API passou nos **29 testes existentes** e num teste adicional de persistência após reinício. Esses testes não cobrem, por si só, todo o escopo de M2.

O relatório da equipe de **27/10 registra uma sessão de 2 h 55 min** e um teste bem-sucedido da integração numa versão anterior. O próprio relato explica que, depois do trabalho paralelo, o aplicativo voltou a usar o mock e a API ficou separada. Isso confirma a pendência de integração da versão examinada. O commit e o envio ainda pendentes naquele relato já estavam incorporados na versão de 28/10 que verificamos. Os testes, build e verificação estática citados acima são da nossa avaliação dessa versão.

As instruções de frontend foram suficientes para iniciar o aplicativo. Para a API, usamos MongoDB local temporário porque a máquina não tinha Docker. O mesmo servidor Express foi executado com as variáveis de ambiente documentadas; não alteramos o código. O seed e o README do backend citam a porta 27017, enquanto o servidor e a instrução principal usam 27018: essa inconsistência continua pendente. Perfis para o ensaio da API foram preparados diretamente pelo modelo de dados, pois não existe endpoint de cadastro de perfil.

Conferimos também o changelog de 26/10, incorporado no commit **00decc3 de 27/10 às 11h52 (Brasília)**. Ele descreve correções e cerca de **50 minutos** de revisão, ajustes, documentação e commit do frontend. Essa data é a do registro no Git, não uma prova do horário de execução. A atribuição do tempo a Patrick veio da informação dos colegas. A revisão em 02/11 repetiu os pontos contestados na mesma versão do corte, sem corrigir o produto para fazê-lo passar.

A planilha **memoria-de-calculo-sr2.xlsx integra este relatório**: contém a conta por atividade, cronograma, responsáveis, capacidade e rede residual. A pasta de evidências guarda resultados, telas, fontes e limitações dos testes.

## 2. Situação geral

| Frente | Situação e justificativa |
|---|---|
| Escopo — vermelho | Dos 33 pacotes examinados, 8 passaram, 20 falharam e 5 não foram demonstrados integralmente. M2 ainda usa mock no frontend e faltam endpoints de atividades, tempo e ranking. |
| Prazo — vermelho | Estimamos 43 h de PSW restantes para 27 h de capacidade prevista até 10/11: faltam 16 h. No cenário conservador da seção 4, a demonstração vai para 24/11, 14 dias após o plano. |
| Custo — vermelho, no cenário | ENT de R$ 5.917,69 supera a linha de base com contingência de R$ 5.766,92 em R$ 150,77, equivalentes a 8 h. Ainda cabe no total com reserva gerencial, mas isso não autoriza consumo da reserva nem cria capacidade. |

**Nossa leitura:** a entrega integrada de M2 em 10/11 não está sustentada pelos dados disponíveis. Há avanços verificáveis, principalmente em relacionamento e confronto, mas ainda precisamos integrar o frontend e completar domínios da API. Não recomendamos aceitar M2 como entregue neste corte.

## 3. Escopo atualizado desde o SR1

“Passou” significa critério observado; “falhou” indica uma condição contrariada pela entrega; “não demonstrado” indica falta de evidência suficiente. A referência continua sendo o dicionário, sem substituir seu critério por aparência da tela. Os 20 pacotes acompanhados no SR1 passaram de 3 para **5 verificados integralmente**; os 13 pacotes de M2 têm **3 verificados**.

### Frontend e apoio a M1

| Pacote | Resultado | Evidência e pendência |
|---|---|---|
| 1.2.1 | Passou | Escopo documenta perfis, 15 casos e limites acadêmicos. |
| 1.2.2 | Não demonstrado | A matriz identifica casos/perfis, mas falta o vínculo completo com fluxo e critério, inclusive Emitir Ranking. |
| 1.2.3 | Falhou | Estados/contratos de Boost, perfis e confronto divergem entre mock e API. |
| 1.2.4 | Falhou | GPS externo permanece disponível sem mudança aprovada; M01 continua aberta. |
| 1.2.5 | Falhou | O percurso completo dos dois perfis encontra erros em Passeios e Cronômetro. |
| 1.3.1 | Passou | Frontend iniciou seguindo o manual; build passou. |
| 1.3.2 | Falhou | Navegação existe, mas dois fluxos não carregam seus dados. |
| 1.3.3 | Falhou | O db.json entregue não contém as coleções passeios e percursos. |
| 1.3.4 | Falhou | Login/troca persistem. Equipe já não vê Match/Chat/Confronto, mas ainda recebe Passeios e Boost, exclusivos de Ciclista na matriz. |
| 1.4.1 | Falhou | Edição/troca funcionam; o menu diferencia perfis, mas Passeios e Boost continuam disponíveis para Equipe, contra a matriz. |
| 1.4.2 | Falhou | Chat agora bloqueia antes da reciprocidade. Boost ordena candidatos previamente marcados, mas a ativação no perfil não altera essa marcação. |
| 1.4.3 | Falhou | Treinos e consultoria passaram; Passeios retorna 404. |
| 1.4.4 | Passou | Convite aguarda aceite simulado da outra parte; resultado exige confirmação antes de encerrar. |
| 1.4.5 | Falhou | Existe modo simulado, mas os percursos retornam 404 e impedem registrar tempo. GPS opcional segue fora da EAP. |
| 1.4.6 | Passou | Pelo critério literal, ranking demonstrativo passou: vitória somou 100 pontos apenas após confirmação bilateral. A emissão por Equipe segue sem demonstração própria. |
| 1.4.7 | Falhou | Os 15 casos completos não passam e não há evidência do registro da demonstração/decisão de M1. |
| 1.7.1 | Não demonstrado | Ainda falta roteiro completo com resultado e decisão para todos os casos. |
| 1.7.2 | Não demonstrado | Correções parciais foram retestadas, mas falta decisão consolidada da equipe sobre as limitações prioritárias restantes. |
| 1.7.3 | Passou | Critério mantido para a instalação do frontend de M1. A ressalva do manual da API está registrada separadamente. |
| 1.7.4 | Não demonstrado | Não há registro de aceite/recusa e encerramento completo. |

### Backend e integração de M2

| Pacote | Resultado | Evidência e pendência |
|---|---|---|
| 1.5.1 | Passou | API iniciou localmente e GET /candidatos respondeu 200 no ensaio isolado. Há ressalva de porta no seed/manual, sem impedir o servidor configurado. |
| 1.5.2 | Passou | Perfis preparados no modelo, Matches, mensagens e Boost permaneceram após reiniciar a API. Não significa que o frontend esteja integrado. |
| 1.5.3 | Falhou | Passeios, treinos e consultorias retornam 404 na API Express. |
| 1.5.4 | Passou | Testes verificam convite, aceite do desafiado e encerramento por quem não registrou o resultado. |
| 1.5.5 | Falhou | Tempo e ranking não têm endpoints/serviços correspondentes na API. |
| 1.5.6 | Falhou | Match/Chat têm testes positivos e negativos; agendamento não existe na API. |
| 1.5.7 | Falhou | Não há endpoint de tempo com validação de percurso. |
| 1.5.8 | Falhou | Os 29 testes passam no módulo existente, mas faltam regras críticas dos domínios ausentes. |
| 1.6.1 | Falhou | O cliente React aponta para json-server na porta 3001. |
| 1.6.2 | Falhou | Os fluxos do frontend persistem no mock, não no MongoDB. |
| 1.6.3 | Falhou | Não existe execução integrada das regras completas contra Express. |
| 1.6.4 | Falhou | Manual e testes não reproduzem uma entrega integrada completa. |
| 1.6.5 | Não demonstrado | Demonstração e aceite são marcos futuros; não antecipamos a decisão. |

**Rastreabilidade dos 15 casos:** Dar Match, Usar Chat, os dois treinos, Marcar/Confirmar Confronto, Registrar Resultado, Confirmar Encerramento, Marcar Consultoria e Conferir Ranking tiveram suas operações centrais demonstradas no frontend. Boost e Passeio falharam; Cronometrar Desempenho ficou bloqueado pelos percursos; Manter Tempo não foi integralmente retestado; Emitir Ranking por Equipe não foi demonstrado. Nenhum desses resultados parciais transforma um pacote reprovado em entrega verificada. A matriz não exige exportar PDF para Emitir Ranking, e não acrescentamos essa exigência.

Os requisitos integrados de atividades, tempo, ranking e validação de treino continuam sem pacote M2 verificado. Match/Chat, confronto e persistência possuem evidências de API, mas ainda não possuem pacote de integração 1.6 verificado. O caso “Manter record” não foi incluído.

### Changelog e resultado observado

O changelog ajuda a localizar mudanças; não substitui a verificação pedida pelo professor. A entrada de 26/10 informa 17 testes de regras, mas ressalva que as telas não foram verificadas no navegador naquela rodada.

| Mudança anunciada | Resultado na versão do corte |
|---|---|
| Menu por perfil | Houve melhoria, mas Passeios e Boost continuam acessíveis para Equipe. A matriz permite ambos apenas a Ciclista. |
| Match recíproco, confronto e ranking | As correções foram demonstradas. Os pacotes 1.4.4 e 1.4.6 passaram; 1.4.2 ainda depende do Boost. |
| Passeios e cronômetro simulado | As telas existem, mas passeios e percursos faltam no db.json versionado, inclusive no commit 00decc3. Os endpoints retornam 404. |
| Boost | Candidatos previamente marcados são ordenados; ativar Boost altera boostAte do usuário, sem atualizar a marcação usada na fila. O fluxo completo continua falhando. |
| API Express | Existe e seus testes passam, mas o frontend permanece no json-server. Implementação da API e integração são entregas distintas. |

Por isso, mantivemos os resultados por pacote e o vermelho do escopo. Não marcamos M1 inteiro como verificado apenas com base no histórico de mudanças.

## 4. Cronograma e caminho crítico

Mantivemos as datas das alocações individuais do plano (seções 5.5/5.6). Elas mostram cada atividade numa janela datada de um dia, embora o Gantt geral mostre barras mais longas. Para VP, usamos a alocação explícita por janela, sem distribuir horas pelos intervalos entre aulas. Para a rede residual, usamos a sequência conservadora do Gantt geral. As diferenças de representação estão registradas em Q13; não alteramos os marcos aprovados.

Não recebemos início/fim reais por atividade. **ND/ND significa início e término reais não documentados**, não trabalho inexistente. O relato de 27/10 registra execução parcial de trabalho relacionado a D09–D12 nessa data, mas não determina o início ou término integral de cada atividade. O commit mostra que o código existia até 28/10; não informa quando cada aluno começou ou terminou. A data de verificação deste relatório não foi usada como término histórico.

Os responsáveis são os grupos designados pelo plano: **PSW = Gabriel Cabral, Hugo Lima e Patrick Cruz; GPTI = Rafael Voigt, Rafael Yahata, Daniel Dezerto e Bernardo Borio.** A planilha mantém os nomes em cada atividade e a divisão planejada por pessoa.

### Atividades PSW

| Atividade / responsável PSW | Início / fim planejados | Início / fim reais | Duração restante no cenário | Situação |
|---|---|---|---|---|
| D01 — Requisitos e critérios | 04/08 / 04/08 | ND / ND | 1,00 h; 0,07 janela | Pendente |
| D02 — Navegação e protótipos | 18/08 / 18/08 | ND / ND | 1,00 h; 0,07 janela | Pendente |
| D03 — Modelo, estados e contratos | 25/08 / 25/08 | ND / ND | 2,00 h; 0,15 janela | Pendente |
| D04 — Base React, rotas e componentes | 01/09 / 01/09 | ND / ND | 1,00 h; 0,07 janela | Pendente |
| D05 — Perfis e relacionamento | 08/09 / 08/09 | ND / ND | 2,00 h; 0,15 janela | Pendente |
| D06 — Atividades e tempo simulado | 15/09 / 15/09 | ND / ND | 2,00 h; 0,15 janela | Pendente |
| D07 — Confrontos, ranking e Boost | 22/09 / 22/09 | ND / ND | 3,00 h; 0,22 janela | Pendente |
| D08 — Integração e verificação de M1 | 06/10 / 06/10 | ND / ND | 3,00 h; 0,22 janela | Pendente |
| D09 — API Express local | 13/10 / 13/10 | ND / ND | 0,00 h; 0,00 janela | Verificada |
| D10 — MongoDB e endpoints de domínio | 27/10 / 27/10 | ND / ND | 10,00 h; 0,74 janela | Pendente |
| D11 — Regras e testes críticos | 03/11 / 03/11 | ND / ND | 6,00 h; 0,44 janela | Pendente |
| D12 — Integração, testes e demonstração M2 | 10/11 / 10/11 | ND / ND | 12,00 h; 0,89 janela | Pendente |

### Atividades GPTI

| Atividade / responsável GPTI | Início / fim planejados | Início / fim reais | Duração restante no cenário | Situação |
|---|---|---|---|---|
| G01 — Termo e Business Case | 24/08 / 24/08 | ND / ND | 0,00 h; 0,00 janela | Verificada |
| G02 — Stakeholders, governança e riscos | 31/08 / 31/08 | ND / ND | 0,00 h; 0,00 janela | Verificada |
| G03 — EAP e rastreabilidade | 14/09 / 14/09 | ND / ND | 2,00 h; 0,13 janela | Pendente |
| G04 — Cronograma, recursos e orçamento | 21/09 / 21/09 | ND / ND | 0,00 h; 0,00 janela | Verificada |
| G05 — Revisão e entrega AV1 | 05/10 / 05/10 | ND / ND | 0,00 h; 0,00 janela | Verificada |
| G06 — Status Report 1 | 26/10 / 26/10 | ND / ND | 0,00 h; 0,00 janela | Verificada |
| G07 — Status Report 2 | 09/11 / 09/11 | ND / ND | 13,50 h; 0,84 janela | Em elaboração |
| G08 — Status Report 3 | 16/11 / 16/11 | ND / ND | 13,50 h; 0,84 janela | Não demonstrada |
| G09 — Encerramento e aceite | 30/11 / 30/11 | ND / ND | 13,50 h; 0,84 janela | Não demonstrada |

A duração restante está em **janelas de capacidade**, não em dias reais de trabalho: 13,5 h por janela para PSW e 16 h para GPTI. É uma estimativa do ensaio de planejamento. Não temos agenda diária nem disponibilidade individual confirmada para converter isso em um compromisso de data.

### Rede residual e data prevista

O cenário conserva a sequência de reparo **D01 → D02 → D03 → D04 → D05 → D06 → D07 → D08**, com 15 h, seguida de **D09 (0 h restante) → D10 (10 h) → D11 (6 h) → D12 (12 h) → M2**. D09 já foi executada mesmo com a verificação completa de M1 pendente: registramos esse trabalho fora da ordem planejada em Q12, sem contar sua execução novamente.

Todas as atividades residuais dessa sequência têm folga zero no cenário serial. Ele não presume sobreposição adicional ou produtividade maior. O caminho das precedências usa as durações restantes e o calendário de capacidade; **não usa IDP para prever a data**. As relações SS da tabela resumida do plano podem permitir uma rede menos conservadora, mas precisam de validação da PSW antes de sustentarem promessa de prazo.

| Janela do cenário | Trabalho residual | Acumulado |
|---|---|---|
| 03/11 — prevista no plano | D01–D07 e 1,5 h de D08 | 13,5 h |
| 10/11 — prevista no plano | 1,5 h de D08, D10 e 2 h de D11 | 27 h |
| 17/11 — extensão hipotética | 4 h de D11 e 9,5 h de D12 | 40,5 h |
| 24/11 — extensão hipotética | 2,5 h finais de D12 | 43 h |

**Previsão de prontidão para demonstração: 24/11/2026, condicionada às premissas acima.** As duas últimas janelas repetem a capacidade de 4,5 h por aluno, mas não estão aprovadas. Sem confirmá-las ou aprovar capacidade adicional antes de 10/11, não existe uma nova data comprometida. Isso não amplia o período medido: o corte continua em 30/10.

A cadeia GPTI é G06 → G07 → G08 → G09, com correção de 2 h em G03 antes de fechar G07. Tem 42,5 h restantes para 48 h previstas até 30/11. Pode estar pronta para o aceite nessa data se a PSW demonstrar M2 em 24/11 e as premissas de disponibilidade se confirmarem. O aceite em si depende do patrocinador.

## 5. Valor agregado, custo e previsão

### Regra de crédito e origem das horas

Adotamos **0/100 por atividade**: VA igual ao orçamento da atividade apenas depois de verificar sua saída contra o recorte aplicável do dicionário; caso contrário, VA zero. Não usamos porcentagem subjetiva de avanço. Um pacote parcialmente funcional não gera crédito parcial. A relação atividade–pacote e a justificativa estão na aba Atividades.

Os pacotes de gestão 1.1 são contínuos: G01/G05 verificam os documentos e sua revisão (1.1.1); G02 verifica a estrutura inicial de riscos/decisões (1.1.2); G04 verifica os instrumentos do plano e seu confronto com os desvios registrados (1.1.4); G06 verifica a rodada de controle de escopo exigida para SR1 (1.1.2/1.1.4). Crédito nessas saídas **não encerra o pacote contínuo de gestão** nem antecipa G07–G09. G03 fica sem crédito pela rastreabilidade incompleta. D09 é a única atividade PSW com todos os critérios de sua saída verificados. **Seu crédito não depende da integração D12**: D09 entrega a API local reproduzível (1.5.1), enquanto D12 entrega os fluxos integrados. D10 permanece com VA zero por seus próprios endpoints faltantes. As 91 h de VA são orçamento creditado, não horas medidas: D09 (13,5) + G01/G02/G04/G05 (4 × 16) + G06 (13,5).

**Há uma sessão cronometrada de 2 h 55 min (175 minutos), em 27/10, mas ainda não temos horas por aluno e atividade.** O relato não identifica os participantes nem divide o tempo entre as tarefas. Portanto, não podemos converter a duração da sessão em horas-pessoa ou distribuí-la entre atividades. Esse é o registro de duração disponível; ele não estabelece quando começou um apontamento contínuo.

Há ainda **cerca de 50 minutos atribuídos a Patrick**, registrados no changelog da rodada de 26/10 e publicados em 27/10. O próprio texto usa uma duração aproximada e mistura revisão, correções e documentação de M1; não oferece divisão por atividade. Não há base para lançar tudo em D09/D10 nem para tratar 2 h 55 min + 50 min como 3 h 45 min de esforço individual medido de M2.

**Limite da reconstrução:** a orientação do professor informada pelo grupo cobre o trabalho anterior ao início da documentação. Não recebemos a semana exata dessa transição nem apontamento completo posterior. Por isso, os **228,5 h usados como CR são uma referência provisória de cálculo**, que estende planejado = gasto a PSW S1–S10 e GPTI S4–S9; essa extensão não está confirmada pela orientação recebida. Não a apresentamos como custo real medido ou reconstrução integralmente validada.

Os dois relatos ocorreram dentro do período já abrangido por essa referência. **Não adicionamos 3 h 45 min nem substituímos parcelas do CR**, pois faltam delimitação e alocação para evitar dupla contagem. As evidências parciais foram preservadas; a falta de registro não significa zero trabalho. VP e VA permanecem calculáveis; CR, VC, IDC e ENT devem ser lidos como cenário provisório até reconciliar as horas.

VP usa o esforço orçado nas janelas até 30/10; CR usa a mesma distribuição apenas no cenário provisório descrito acima. G07 está em elaboração antes da janela planejada, mas suas horas efetivas são desconhecidas e não foram acrescentadas por estimativa. G07 não recebe crédito neste corte. Essa lacuna está em Q14. A igualdade VP=CR decorre dessa hipótese, não de desempenho observado.

| Ativ. | Planejado h | VP h | CR reconstruído h | Restante estimado h | VA h (0/100) |
|---|---|---|---|---|---|
| D01 | 13,50 | 13,50 | 13,50 | 1,00 | 0,00 |
| D02 | 13,50 | 13,50 | 13,50 | 1,00 | 0,00 |
| D03 | 13,50 | 13,50 | 13,50 | 2,00 | 0,00 |
| D04 | 13,50 | 13,50 | 13,50 | 1,00 | 0,00 |
| D05 | 13,50 | 13,50 | 13,50 | 2,00 | 0,00 |
| D06 | 13,50 | 13,50 | 13,50 | 2,00 | 0,00 |
| D07 | 13,50 | 13,50 | 13,50 | 3,00 | 0,00 |
| D08 | 13,50 | 13,50 | 13,50 | 3,00 | 0,00 |
| D09 | 13,50 | 13,50 | 13,50 | 0,00 | 13,50 |
| D10 | 13,50 | 13,50 | 13,50 | 10,00 | 0,00 |
| D11 | 6,00 | 0,00 | 0,00 | 6,00 | 0,00 |
| D12 | 6,00 | 0,00 | 0,00 | 12,00 | 0,00 |
| G01 | 16,00 | 16,00 | 16,00 | 0,00 | 16,00 |
| G02 | 16,00 | 16,00 | 16,00 | 0,00 | 16,00 |
| G03 | 16,00 | 16,00 | 16,00 | 2,00 | 0,00 |
| G04 | 16,00 | 16,00 | 16,00 | 0,00 | 16,00 |
| G05 | 16,00 | 16,00 | 16,00 | 0,00 | 16,00 |
| G06 | 13,50 | 13,50 | 13,50 | 0,00 | 13,50 |
| G07 | 13,50 | 0,00 | 0,00 | 13,50 | 0,00 |
| G08 | 13,50 | 0,00 | 0,00 | 13,50 | 0,00 |
| G09 | 13,50 | 0,00 | 0,00 | 13,50 | 0,00 |
| Total | 281,00 | 228,50 | 228,50 | 85,50 | 91,00 |

### Contas e interpretação

Taxa-sombra do plano: **R$ 18,8461538/h**. Os valores monetários são simulação econômica, com desembolso previsto de R$ 0. Mantivemos a precisão da taxa nas fórmulas e arredondamos somente a apresentação.

| Indicador | Conta | Resultado |
|---|---|---|
| VP | 228,5 h × taxa | R$ 4.306,35 |
| VA | 91 h × taxa | R$ 1.715,00 |
| CR | 228,5 h reconstruídas × taxa | R$ 4.306,35 |
| VPr | VA − VP = −137,5 h × taxa | −R$ 2.591,35 |
| VC | VA − CR = −137,5 h × taxa | −R$ 2.591,35 |
| IDP | 91 ÷ 228,5 | 0,3982 |
| IDC | 91 ÷ 228,5 | 0,3982 |

Há menos trabalho com critério integralmente verificado do que o plano previa. VPr expressa a diferença em valor orçado, não dias de atraso; VC compara crédito com CR de referência, não demonstra que o esforço foi desperdiçado. **0,3982 não significa “39,82% do aplicativo pronto”**: é a relação entre valor creditado e planejado. O 0/100 retém todo o valor de atividades com pendências, mesmo quando boa parte do código existe. Como CR de referência foi igualado a VP, IDC e IDP são iguais. **IDP = 0,3982 indica crédito abaixo do planejado; IDC = 0,3982 é condicionado à hipótese de CR**, sem comprovar ineficiência real dos alunos. A conta usa valores não arredondados: 91 ÷ 228,5. Usar R$ 18,85/h nas fórmulas mudaria os totais; mantivemos a taxa exata do plano.

### EPT e ENT

Usamos uma **estimativa de baixo para cima**, vinculada às pendências verificadas: EPT = soma do esforço restante × taxa; ENT = CR + EPT. A aba Atividades mostra a composição de cada estimativa. São estimativas técnicas para revisão da PSW/GPTI, não horas apontadas. Não somamos a contingência novamente à EPT.

| Parcela | Conta em horas | Custo simulado |
|---|---|---|
| PSW restante | M1 15 + endpoints 10 + regras 6 + integração 12 = 43 | R$ 810,38 |
| GPTI restante | G03 2 + G07/G08/G09 40,5 = 42,5 | R$ 800,96 |
| EPT | 43 + 42,5 = 85,5 | R$ 1.611,35 |
| ENT | 228,5 + 85,5 = 314 | R$ 5.917,69 |
| Trabalho originalmente orçado | 281 | R$ 5.295,77 |
| Linha de base com contingência | 281 + 25 = 306 | R$ 5.766,92 |
| Diferença ENT − linha de base | 314 − 306 = 8 | R$ 150,77 |

Os 25 h de contingência não têm atividade ou crédito próprios: não geram VP/VA por decurso do tempo. A reserva gerencial de **R$ 403,68** fica fora da linha de base; o teto com essa reserva é **R$ 6.170,60**. ENT cabe nesse teto por R$ 252,91, mas excede a linha de base no cenário de CR reconstruído. Sem reconciliar as horas posteriores ao início da documentação, essa projeção não é uma medição de estouro real. A autorização financeira não resolve o déficit de horas de PSW.

## 6. Recursos e capacidade restante

Os nomes abreviados abaixo correspondem aos integrantes do plano. Na coluna Apontamento, **ND significa falta de registro individual utilizável**, não zero esforço. Patrick tem um relato aproximado de 50 min, ainda sem divisão por atividade; a sessão de 2 h 55 min continua sem participantes identificados. A capacidade é **prevista e não confirmada**. Intervalos entre aulas não criam horas extras. Não transferimos capacidade livre de GPTI para programação.

| Pessoa | Plano total h | CR reconstruído h | Apontamento | Restante estimado h | Capacidade futura h |
|---|---|---|---|---|---|
| Gabriel Cabral | 49,00 | 45,00 | ND | 14,33 | 9,00 até 10/11 |
| Hugo Lima | 49,00 | 45,00 | ND | 14,33 | 9,00 até 10/11 |
| Patrick Cruz | 49,00 | 45,00 | ~50 min, sem rateio | 14,33 | 9,00 até 10/11 |
| Rafael Voigt | 34,00 | 23,50 | ND | 11,00 | 4 até 10/11; 12 até 30/11 |
| Rafael Yahata | 34,00 | 23,50 | ND | 11,00 | 4 até 10/11; 12 até 30/11 |
| Daniel Dezerto | 34,00 | 23,50 | ND | 11,00 | 4 até 10/11; 12 até 30/11 |
| Bernardo Borio | 32,00 | 23,00 | ND | 9,50 | 4 até 10/11; 12 até 30/11 |

PSW: **43 h necessárias versus 27 h disponíveis no plano**, déficit de 16 h. O cenário distribui 14,33 h restantes por pessoa contra 9 h de capacidade, déficit médio de 5,33 h por pessoa; essa divisão equilibrada ainda precisa ser confirmada. Não é disponibilidade declarada pelos alunos.

GPTI: **42,5 h necessárias versus 48 h previstas até 30/11**, margem de 5,5 h. Antes da demonstração de 10/11, cabem G03 (2 h) e G07 (13,5 h) nas 16 h da janela de 09/11. Não usamos as 2,5 h de capacidade não consumida de S9 como se pudessem ser recuperadas no futuro. A distribuição por pessoa e atividade está na aba Apontamento como cenário reconstruído; não atribuímos os 50 min a uma atividade sem evidência.

## 7. Questões e mudanças

Os prazos abaixo são **propostos em 30/10**, não datas de compromisso já confirmadas. O esforço indicado já está dentro da EPT; não deve ser somado outra vez. Uma questão pode afetar vários pacotes.

| Registro / dono / prazo | Fato e impacto no escopo, prazo e custo |
|---|---|
| Q01 — Gabriel / 03/11 | Menu já muda por perfil, mas Passeios e Boost permanecem visíveis para Equipe. Mantém 1.3.4/1.4.1 pendentes; correção em D05, 2 h. |
| Q02/Q05 — Hugo / 30/10 | Reciprocidade e confronto bilateral corrigidos no frontend e retestados. Encerramos esses defeitos específicos; integração M2 segue em Q11. Sem horas extras além das estimadas. |
| Q03 — Patrick / 03/11 | Boost do perfil não propaga prioridade no mock. Mantém 1.4.2 pendente; D07, 3 h incluindo reteste de desempenho. |
| Q04/Q06 — Gabriel e Patrick / 03/11 | Passeios/percursos ausentes causam 404. Treinos/consultoria passaram, mas 1.4.3/1.4.5 seguem pendentes; D04+D06, 3 h. |
| Q07 — Hugo / 03/11 | Recálculo de ranking corrigido; emissão por Equipe ainda não demonstrada. Falta de rastreabilidade tratada em D01/G03, 3 h. |
| Q08/Q09 — Rafael Voigt / 02/11 | Roteiro integral e registros de demonstração/decisão de M1 não comprovados. Não inventamos aceite ou atraso histórico de entrega; D02+D03+D08, 6 h de preparação/revisão. Registro histórico depende de evidência do grupo. |
| Q10 — Gabriel / 03/11 | Domínios de API ausentes e seed/manual com portas distintas. D10, 10 h; bloqueia validações e integração. |
| Q11 — Gabriel / 03/11 | Frontend usa mock. D11+D12, 18 h; impede critérios integrados de M2. |
| Q12 — Rafael Voigt / 02/11 | Déficit PSW de 16 h e previsão 24/11; D09 foi executada antes da verificação completa de M1. Caminho fora da sequência e atraso previsto exigem decisão. Não acrescenta esforço por si só. |
| Q13 — Rafael Yahata / 02/11 | Datas reais ausentes; barras gerais, relações SS e janelas individuais do plano não coincidem totalmente. Afeta precisão da rede/VP; esclarecimento dentro das 13,5 h de G07. Marcos permanecem 10/11 e 30/11. |
| Q14 — Bernardo / 02/11 | Sessão de 2 h 55 min sem participantes e relato de ~50 min de Patrick sem divisão por atividade. Falta delimitar o período autorizado para reconstrução e reconciliar as horas posteriores. CR/IDC/ENT ficam provisórios. Bernardo deve consolidar registros disponíveis e identificar lacunas, sem inventar rateios. Acompanhamento em G07. |
| Q15 — Rafael Voigt / 02/11 | ENT excede a linha de base em 8 h/R$ 150,77. Requer decisão sobre recursos/reserva; a projeção já inclui esse desvio. |

| Mudança / responsável / decisão até | Situação e efeito |
|---|---|
| M01 — GPS/mapa externo / Rafael Voigt / 02/11 | Já aberta no SR1, permanece sem aprovação. Recomendamos retirar/desabilitar da entrega avaliada, dentro de D06. Não creditar GPS como cumprimento da simulação. |
| M02 — Desfazer Match e Cancelar Confronto / Daniel / 02/11 | Funções entregues sem pacote próprio ou aprovação do patrocinador informada. O relato de 27/10 registra o pedido de Desfazer Match, mas não comprova aprovação de mudança. Registro para decisão de enquadramento; o dicionário não prevê explicitamente esses fluxos. Recomendamos limitar a demonstração ao escopo aprovado até a decisão. Horas históricas específicas são desconhecidas; o CR não permite separá-las. Nenhuma hora adicional estimada para só deixar de demonstrar. |
| M03 — Reprogramação da demonstração M2 / Rafael Voigt / 02/11 | Proposta deste relatório: 10/11 → 24/11, com 43 h PSW restantes. Nenhuma mudança aprovada. Efeito: +14 dias, mesmas horas da EPT, se mantida a capacidade e sem novo retrabalho. |

Não confundimos correção de defeito com aumento de escopo: completar endpoints, corrigir dados e integrar o frontend já estão na EAP. A confirmação atual de M2 como aprovado foi informada pelo grupo; não criamos um ID fictício para ela.

## 8. Decisões e próximas ações

Pedimos ao patrocinador uma decisão até **02/11**, após a PSW revisar as estimativas:

| Opção | Efeito em horas e prazo |
|---|---|
| Manter M2 em 10/11 | Confirmar pelo menos **16 h adicionais de capacidade PSW** antes do marco, além das 27 h do plano, e validar a sequência/atribuições. EPT PSW permanece 43 h; as 16 h são capacidade adicional, não esforço a somar novamente. Sem essa confirmação, não recomendamos prometer a data. |
| Reprogramar a demonstração para 24/11 | Confirmar janelas de trabalho em 17 e 24/11. Mantém **43 h PSW restantes** e ENT de 314 h no cenário; dispensa concentrar as 16 h excedentes antes de 10/11. Mantém o objetivo de prontidão GPTI em 30/11, sujeito à verificação e aceite. |

**Nossa recomendação:** reprogramar a demonstração se não for possível confirmar a capacidade adicional para 10/11. A previsão de 24/11 depende das janelas e estimativas descritas na seção 4. Pedimos também uma decisão sobre o excedente de R$ 150,77 projetado no cenário provisório de custos e sobre M01/M02. A decisão sobre prazo, recursos e aceite permanece com o patrocinador.

| Próxima ação | Responsável | Prazo proposto |
|---|---|---|
| Revisar as 43 h restantes, a rede e a divisão entre os 3 alunos | Gabriel, Hugo e Patrick | 02/11 |
| Confirmar capacidade, semana de início da documentação e registros individuais; reconciliar relatos de tempo por atividade | Todos; Bernardo consolida | 02/11 |
| Validar crédito 0/100, índices e recomendação; registrar decisão do patrocinador | Rafael Voigt, Rafael Yahata, Daniel e Bernardo | 02/11 |
| Corrigir dados locais, menus e Boost; retestar M1 | PSW | 03/11, sujeito à capacidade confirmada |
| Completar endpoints e executar integração conforme rede aprovada | PSW | 10/11 se houver reforço; cenário alternativo 24/11 |
| Consolidar evidências integradas e preparar decisão de aceite | GPTI | 30/11, condicionado à entrega demonstrada |

## Referências e evidências

Fontes públicas da versão examinada, acessíveis pelos links abaixo:

- [Plano de Projeto v7](https://github.com/cruzPatrick/ciclaPlus/blob/256a8e016038a129f3812bd6c35c13a7e2992b78/docs/plano-de-projetoV7.md), seções 4–6: escopo, atividades, calendário, capacidade e orçamento.
- [Dicionário da EAP](https://github.com/cruzPatrick/ciclaPlus/blob/256a8e016038a129f3812bd6c35c13a7e2992b78/docs/dicionario-eap.md): critérios observáveis usados na avaliação.
- [Versão examinada no GitHub](https://github.com/cruzPatrick/ciclaPlus/tree/256a8e016038a129f3812bd6c35c13a7e2992b78).
- [Changelog consultado](https://github.com/cruzPatrick/ciclaPlus/blob/256a8e016038a129f3812bd6c35c13a7e2992b78/mudancas/changelog.md), entrada de 26/10 e relato de ~50 min; [commit que incluiu o registro](https://github.com/cruzPatrick/ciclaPlus/commit/00decc3e456272ec1baeabaa5ebf349401826c03), publicado em 27/10.

**Documentos complementares no pacote ZIP:** extraia e abra a pasta status-report-2.

- Memória de cálculo: memoria-de-calculo-sr2.xlsx, junto do relatório.
- Matriz de requisitos e Status Report 1: na pasta evidencias/fontes, arquivos Cicla_Matrizes_de_Requisitos.pdf e status-report-1.md.
- Relatório de atividades de 27/10: na pasta evidencias/fontes, arquivo relatorio-atividades-dev-2026-10-27.md.
- Revalidação de 02/11: na pasta evidencias/revisao-colegas, arquivo reteste.json.
- Guia das evidências: arquivo LEIA-ME.md na pasta evidencias.
