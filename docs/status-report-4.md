# Cicla+ — Status Report 4

**Data de status: 03/12/2026. Período coberto: 17/11/2026 a 03/12/2026.**

A GPTI registrou em 03/12 que a PSW informou ter finalizado o projeto. Adotamos a **main, commit 63bcdcf**, como referência pública para verificar a entrega. É a mesma versão testada em 01/12. O aceite formal segue pendente. Usamos ND para informações indisponíveis.

**Premissa de encerramento registrada em 04/12.** A PSW encerrou suas atividades, sem novas correções previstas. A GPTI usará a versão avaliada e as evidências disponíveis para registrar as limitações e encaminhar as pendências ao patrocinador.

## 1. Situação geral e mudanças desde a revisão anterior

A consulta de **03/12** confirmou o mesmo commit da revisão de 01/12. As duas outras branches públicas já estão incorporadas à main. O último commit é o merge do **PR #5**, em 27/11 às 15h47, horário de Brasília. Ele corrigiu a exigência de Match no treino individual, criou o catálogo de percursos na API e ligou o Cronômetro simulado a esse catálogo. O histórico do Git registra essas correções, que ainda não têm entrada no changelog.

| Área | Situação e justificativa |
|---|---|
| Escopo e qualidade — vermelho | Os critérios 1.4.5, 1.5.6 e 1.5.7 passaram no teste de 01/12. Restam dois domínios sem endpoints, falhas de integração e pendências nos perfis e Boost. |
| Prazo — vermelho | O marco PSW de 10/11 passou há 23 dias, e o de 30/11 passou há 3 dias. A conclusão foi informada pela PSW, com data efetiva de término e aceite formal ainda sem registro disponível. |
| Custo e recursos — não aferíveis por completo | VP = 281 h; VA = 118 h; IDP = 0,4199. Horas finais conhecidas: 6h12. CR total, esforço restante e disponibilidade individual continuam ND. |
| Engajamento e comunicações — amarelo | A GPTI recebeu da PSW a informação de conclusão. Demonstração integral e aceite seguem sem registro disponível. SR2/SR3 entregues, com publicação na main pendente. |
| Riscos — vermelho | Cinco riscos ocorridos e três em aberto. As correções são resposta parcial comprovada; integração e decisões de encerramento continuam pendentes. |

Recomendamos submeter as pendências de M2 ao patrocinador e manter o aceite integral pendente até a decisão. O prazo acadêmico é **07/12**, quatro dias após este corte. Os marcos planejados permanecem registrados para a comparação final.

## 2. Escopo, requisitos e qualidade

Na execução de **01/12**, os **81 testes** passaram, com **zero falhas**. A compilação e a checagem de código também passaram. Como a revisão de 03/12 encontrou o mesmo commit, usamos os resultados dessa execução. Nos ensaios adicionais, treino sem Match ou com avaliação apenas unilateral retornou **403**; após Match recíproco, retornou **201**. Chat também foi recusado sem Match e permitido com Match. Tempo com percurso inexistente ou nome divergente retornou **400**; com percurso válido, **201**. Outra conta não conseguiu editar o tempo alheio (**404**).

Nas telas, fizemos login e agendamos treino com parceiro obtido da API. O Cronômetro simulado carregou os quatro percursos, recusou a divergência e registrou um tempo válido. Editamos o tempo e conferimos o novo valor em “Melhores tempos por percurso”. Após reiniciar a API, o treino e o tempo editado continuaram disponíveis. **O bloqueio do Cronômetro foi resolvido.**

| Pacotes / questão | Resultado no corte atual |
|---|---|
| 1.4.5 e 1.5.7 / Q06 | Passaram: registro simulado, edição, percurso correspondente/divergente e persistência verificados. A falha do Cronômetro deste recorte está resolvida. |
| 1.5.6 / Q10 e Q11 | Passou na API: Chat e treino recusados sem Match e permitidos após reciprocidade. Isso não fecha a integração da interface de Match. |
| 1.4.3 e 1.5.3 / Q04 e Q10 | Treino individual corrigido e demonstrado. Passeios segue bloqueado no mock; Passeios e Consultorias retornam 404 na API. O pacote completo continua pendente. |
| 1.4.2 e 1.6.1–1.6.3 / Q03 e Q11 | Treino lê Matches da API; Descoberta/Chat ainda usam mock. O efeito integrado do Boost permanece não demonstrado. |
| 1.4.6 e 1.5.5 / Q07 | Melhor tempo por percurso funciona. Resultado de confronto ainda é gravado no mock, enquanto o ranking geral lê a API. A pontuação integrada continua pendente. |
| 1.4.1 e 1.3.4 / Q01 | Menus de Equipe continuam com permissões incompatíveis com o planejado. O arquivo de navegação não mudou; mantemos a evidência anterior. |
| 1.6.4–1.6.5 e 1.7 / Q08, Q09 e Q11 | Recortes corrigidos retestados. Faltam roteiro completo dos 15 casos, demonstração/decisões registradas e preparação do encerramento. |

Na rastreabilidade, **REQ-04** tem a regra de treino verificada e **REQ-05**, o fluxo simulado de tempo/percurso verificado. Os pacotes de agrupamento ainda podem estar pendentes por outros critérios: isso não desfaz esses resultados específicos. **REQ-03** continua parcial por Passeios/Consultorias; **REQ-06**, por confronto–ranking; **REQ-08**, por Boost; e **REQ-09**, pelos menus. REQ-01/02/07 conservam os recortes anteriores, sem novo aceite integrado. REQ-10 continua sem comprovação do roteiro inteiro. Não introduzimos “Manter record”.

A matriz **verificacao-eap.md** copia os critérios dos 37 pacotes-folha. Ela reúne os resultados dos testes anteriores e as limitações conhecidas. O teste do pacote 1.4.5 cobriu o modo simulado. O GPS opcional continua sujeito à decisão de escopo.

O ensaio usou contas fictícias, Edge automatizado e MongoDB real 8.2.6 em banco isolado. Criamos o Match diretamente pela API e copiamos o mock entregue **sem acrescentar dados**; o tempo nasceu na tela do Cronômetro. Assim, o teste comprova o treino com Match já existente na API, mas não prova que “Dar Match” na interface alimente esse mesmo fluxo. Essa separação de dados permanece em Q11. O código do produto não foi alterado.

## 3. Prazo, valor agregado e recursos

A linha de base previa **D10 → D11 → D12**, após D09. D10 cobre parte dos domínios. D11 tem regras corrigidas, e a integração e a demonstração integral de D12 seguem pendentes. O desenvolvimento da PSW foi encerrado conforme informado pela GPTI. A data efetiva do marco M2 e o esforço para cumprir os critérios pendentes seguem ND.

Mantemos a regra **0/100 por atividade**, conforme o critério completo verificado. Os critérios verificados em 01/12 cobrem partes de atividades do cronograma. A informação de conclusão da PSW fica registrada nas comunicações. Por isso, o VA permanece **118 h orçadas**: D09; G01/G02/G04/G05; G06/G07/G08. SR2 e SR3 continuam **entregues quanto à elaboração e entrega documental**, conforme a gerência; publicar seus arquivos não é condição para retirar esse crédito. Isso não representa aceite do patrocinador nem horas trabalhadas novas.

As tabelas preservam início/fim planejados da linha de base. Os responsáveis são as equipes abaixo; datas reais completas, CR e esforço restante por atividade continuam ND. “Pendente” significa critério integral ainda não verificado, e não ausência de trabalho.

**Atividades PSW**

| Atividade / equipe | Início/fim plano | Início/fim real | VP / VA (h) | Situação |
|---|---|---|---|---|
| D01 — Requisitos e critérios | 04/08 / 04/08 | ND / ND | 13,5 / 0,0 | Pendente; restante ND |
| D02 — Navegação e protótipos | 18/08 / 18/08 | ND / ND | 13,5 / 0,0 | Pendente; restante ND |
| D03 — Modelo, estados e contratos | 25/08 / 25/08 | ND / ND | 13,5 / 0,0 | Pendente; restante ND |
| D04 — Base React, rotas e componentes | 01/09 / 01/09 | ND / ND | 13,5 / 0,0 | Pendente; restante ND |
| D05 — Perfis e relacionamento | 08/09 / 08/09 | ND / ND | 13,5 / 0,0 | Pendente; restante ND |
| D06 — Atividades e tempo simulado | 15/09 / 15/09 | ND / ND | 13,5 / 0,0 | Pendente; restante ND |
| D07 — Confrontos, ranking e Boost | 22/09 / 22/09 | ND / ND | 13,5 / 0,0 | Pendente; restante ND |
| D08 — Integração e verificação de M1 | 06/10 / 06/10 | ND / ND | 13,5 / 0,0 | Pendente; restante ND |
| D09 — API Express local | 13/10 / 13/10 | ND / ND | 13,5 / 13,5 | Verificada; restante 0 h |
| D10 — MongoDB e endpoints de domínio | 27/10 / 27/10 | ND / ND | 13,5 / 0,0 | Pendente; restante ND |
| D11 — Regras e testes críticos | 03/11 / 03/11 | ND / ND | 6 / 0 | Pendente; restante ND |
| D12 — Integração, testes e demonstração M2 | 10/11 / 10/11 | ND / ND | 6 / 0 | Pendente; restante ND |

**Atividades GPTI**

| Atividade / equipe | Início/fim plano | Início/fim real | VP / VA (h) | Situação |
|---|---|---|---|---|
| G01 — Termo e Business Case | 24/08 / 24/08 | ND / ND | 16 / 16 | Verificada; restante 0 h |
| G02 — Stakeholders, governança e riscos | 31/08 / 31/08 | ND / ND | 16 / 16 | Verificada; restante 0 h |
| G03 — EAP e rastreabilidade | 14/09 / 14/09 | ND / ND | 16 / 0 | Pendente; restante ND |
| G04 — Cronograma, recursos e orçamento | 21/09 / 21/09 | ND / ND | 16 / 16 | Verificada; restante 0 h |
| G05 — Revisão e entrega AV1 | 05/10 / 05/10 | ND / ND | 16 / 16 | Verificada; restante 0 h |
| G06 — Status Report 1 | 26/10 / 26/10 | ND / ND | 13,5 / 13,5 | Verificada; restante 0 h |
| G07 — Status Report 2 | 09/11 / 09/11 | ND / ND | 13,5 / 13,5 | Entregue; restante 0 h |
| G08 — Status Report 3 | 16/11 / 16/11 | ND / ND | 13,5 / 13,5 | Entregue; restante 0 h |
| G09 — Encerramento e aceite | 30/11 / 30/11 | ND / ND | 13,5 / 0,0 | Pendente; restante ND |

PSW: Gabriel, Hugo e Patrick. GPTI: Rafael Voigt, Rafael Yahata, Daniel e Bernardo. A memória de cálculo detalha nomes, esforço planejado, regra de crédito e campos de realizado/restante. G09 permanece pendente após a data planejada de 30/11; não atribuímos conclusão ao encerramento pela simples passagem da data.

| Indicador | Conta | Resultado |
|---|---|---|
| VP | 147 h PSW + 134 h GPTI; 281 × R$ 18,8461538/h | R$ 5.295,77 |
| VA | 13,5 h D09 + 64 h G01/G02/G04/G05 + 40,5 h G06/G07/G08; 118 × taxa | R$ 2.223,85 |
| VPr | (118 − 281) × taxa | −R$ 3.071,92 |
| IDP | 118 ÷ 281 | 0,4199 |
| CR / VC / IDC | CR total incompleto; VC = VA − CR; IDC = VA ÷ CR | ND |
| EPT / ENT | EPT = esforço restante × taxa; ENT = CR + EPT | ND |

O VP subiu de 267,5 para 281 h porque G09, orçada em 13,5 h, estava prevista para 30/11. O VA ficou em 118 h; por isso, o IDP mudou de 0,4411 para **0,4199**. A queda resulta da comparação com o trabalho que já deveria estar concluído nesta data, sem retirar o crédito das correções feitas. O índice não significa “41,99% do aplicativo pronto”. A taxa-sombra é acadêmica, sem desembolso real.

**Horas finais aceitas:** Hugo, **2h55**; Patrick, **50 min + 2h27 = 3h17**; total **6h12 (372 min)**. Não há novo relato de horas disponível nesta consulta. Mantemos as durações como verdadeiras e finais, sem inferir horas de commits nem atribuir zero a quem não tem registro. Esse total inclui histórico anterior ao SR4 e não cobre o CR completo. A orientação de previsto = gasto antes do início da documentação não foi estendida a períodos posteriores sem delimitação.

| Pessoa | Horas planejadas totais | Horas finais conhecidas | Capacidade restante em 03/12 |
|---|---|---|---|
| Gabriel Cabral | 49 h | ND; correções publicadas | Calendário original encerrado; disponibilidade atual ND |
| Hugo Lima | 49 h | 2h55 | Calendário original encerrado; disponibilidade atual ND |
| Patrick Cruz | 49 h | 3h17 | Calendário original encerrado; disponibilidade atual ND |
| Rafael Voigt | 34 h | ND | Calendário original encerrado; disponibilidade atual ND |
| Rafael Yahata | 34 h | ND | Calendário original encerrado; disponibilidade atual ND |
| Daniel Dezerto | 34 h | ND | Calendário original encerrado; disponibilidade atual ND |
| Bernardo Borio | 32 h | ND | Calendário original encerrado; disponibilidade atual ND |

O calendário original previa 16 h de capacidade GPTI em 30/11. As horas utilizadas e a disponibilidade da GPTI até 07/12 continuam ND. O encaminhamento de encerramento considera apenas ações da GPTI e do patrocinador.

## 4. Partes interessadas e comunicações

A GPTI conversou com a PSW e registrou a informação de que a equipe finalizou seu trabalho. O relato recebido até 03/12 informa a conclusão. A identificação de outra versão, demonstração integral, novas horas e decisão de aceite seguem sem registro disponível. A última contribuição publicada é a correção f54f064, incorporada por Gabriel no PR #5.

| Integrante / meta Líder | Evidência e ação necessária |
|---|---|
| Gabriel / PSW | PR #5 incorporado e correções retestadas. |
| Hugo / PSW | Contribuição registrada no acompanhamento, com 2h55 declaradas. |
| Patrick / PSW | Autenticação, perfil e ranking preservados. Foram registradas 3h17. |
| Rafael Voigt / GPTI | SR2/SR3 entregues e contato anterior com PSW relatado. Pedir decisão sobre pendências e registrar o retorno do patrocinador. |
| Rafael Yahata / GPTI | Responsabilidades no plano; sem nova evidência individual. Consolidar pendências e lições com fato, causa e tratamento. |
| Daniel / GPTI | Responsabilidades de qualidade/mudanças no plano. Conferir o roteiro final e formalizar as decisões necessárias. |
| Bernardo / GPTI | SR1 publicado em e357fee; SR2/SR3 ainda ausentes na main. Consolidar o arquivo e as evidências finais. |

As ações atribuídas são propostas para concluir o trabalho, não confirmação de que já foram executadas. O professor continua responsável pelo aceite formal; público ciclista e instituição permanecem nos limites acadêmicos e fictícios.

| Comunicação prevista | Situação no corte / ação |
|---|---|
| Patrocinador: síntese e reunião/demonstração nos marcos | SR2/SR3 entregues, conforme gerência; mensagem do commit e357fee registra envio via Teams. Não há novo aceite disponível. Registrar decisões antes de encerrar. |
| GPTI + PSW: repositório/quadro semanal | PR #5 e SR1 disponíveis. SR2/SR3 continuam ausentes na main, apesar da publicação prevista para 27/11. Completar o arquivo; commits não comprovam toda a cadência semanal. |
| GPTI + PSW: reunião semanal | Em conversa relatada pela GPTI, a PSW informou a conclusão. A cadência semanal continua sem comprovação. Registrar o relato e a referência da entrega. |
| Público ciclista: demonstração autorizada | Sem autorização/sessão informada. Confirmar a necessidade com o professor, sem criar evento fora do planejado. |
| Instituição: contato apenas autorizado | Sem novo contato operacional informado. Manter a condição de autorização. |

A entrega dos SR2/SR3 foi informada pela GPTI. Na consulta de 03/12, a pasta docs da main trazia apenas o SR1 entre os relatórios de status.

## 5. Riscos e contingência

Mantemos **cinco riscos ocorridos, três em aberto e nenhum fechado**. A resposta técnica melhorou, mas ainda falta resolver ou decidir os efeitos residuais. Um risco ocorrido conserva seu histórico; só registraremos fechamento com o tratamento e a decisão correspondentes.

| Risco / dono | Estado | Resposta, evidência e próximo tratamento |
|---|---|---|
| RT01 / Hugo | Ocorrido | Cronômetro desbloqueado e treino/tempo persistidos. Passeios e integração completa ainda pendentes; resposta parcial comprovada. |
| RT02 / Patrick | Ocorrido | 81 testes passaram; Match e percurso agora recusam entradas indevidas nos casos testados. Restam módulos ausentes e integração; não fechar apenas pela suíte. |
| RT03 / Rafael Voigt | Ocorrido | Marcos de 10/11 e 30/11 ultrapassados. A PSW informou conclusão até o corte. A GPTI ainda precisa registrar a decisão sobre os critérios pendentes. |
| RT04 / Gabriel | Em aberto | API iniciou e preservou treino/tempo após reinício. Demonstração completa ainda depende dos fluxos restantes. |
| RG01 / Rafael Yahata | Ocorrido | M01–M04 sem decisão nova disponível. Enquadrar extras e qualquer retirada de escopo antes do encerramento. |
| RG02 / Rafael Voigt | Em aberto no corte | A contribuição de Gabriel está registrada no PR #5. A revisão de 04/12 registra o fim das atividades da PSW. A GPTI encaminha as pendências e consolida o tratamento final no termo. |
| RG03 / Bernardo | Ocorrido | SR2/SR3 entregues; arquivo no GitHub ainda incompleto. Persistem lacunas de horas e decisões; atualizar os documentos vivos e referências. |
| RG04 / Daniel | Em aberto | Sem implantação real ou nova demanda institucional informada. Preservar dados fictícios e limites acadêmicos. |

A contingência original é **25 h (15 PSW + 10 GPTI), R$ 471,15**; a reserva gerencial é R$ 403,68, fora da linha de base. **Consumo e saldo continuam ND.** Não atribuímos automaticamente as 6h12 à reserva. As correções comprovam tratamento técnico, sem comprovar quanto da contingência foi utilizado.

## 6. Questões, mudanças e o que falta para encerrar

**Correções verificadas em 01/12:** Q06 no recorte do Cronômetro/percurso simulado; em Q10, ausência da rota de percursos e validações de treino/tempo; em Q11, ligação do seletor de parceiros e do Cronômetro à API. A unificação das branches já estava resolvida no PR #4. Essas correções não encerram todos os recortes de Q10/Q11.

**Ainda aberto:** Q01 (perfis), Q03 (Boost), Q04 (Passeios), Q07 (confronto–ranking), Q08/Q09 (roteiro/registro de M1), Q10 (Passeios/Consultorias na API), Q11 (integração completa), Q12/Q13 (prazo, rede e datas reais), Q14/Q15 (cobertura/rateio de horas e custo) e Q16 (comprovação de comunicações/engajamento). Q02/Q05 conservam as correções anteriores de reciprocidade/bilateralidade. As lacunas de horas não questionam as durações finais relatadas.

**Q17 — arquivo dos relatórios:** SR2 e SR3 permanecem entregues. Seus arquivos Markdown ainda estão ausentes da main 63bcdcf no corte de 03/12. Bernardo consolida o arquivo com a GPTI até 07/12, conforme encaminhamento proposto.

M01 (GPS), M02 (extras de relacionamento), M03 (reprogramação proposta) e M04 (extras de perfil/exclusão) seguem sem decisão nova disponível. O PR #5 corrige trabalho previsto e não aprova extras ou mudança de prazo. A aprovação de M2 foi informada pelo grupo; os documentos do repositório ainda o descrevem como extensão condicionada. Precisamos conciliar esse registro sem inventar data de aprovação ou reescrever a linha de base sem decisão.

| Próxima ação | Responsável proposto | Prazo proposto / resultado esperado |
|---|---|---|
| Registrar o comunicado da PSW e vincular a versão avaliada às evidências de 01/12 | Daniel e Bernardo | 04/12 — versão e evidências identificadas |
| Consolidar os resultados disponíveis dos 15 casos e levar as pendências e M01–M04 ao patrocinador | Rafael Voigt e Rafael Yahata, com GPTI | 05/12 — registrar a decisão e justificar os itens sem verificação completa |
| Arquivar os relatórios finais no GitHub e conferir referências | Bernardo, com GPTI | Até 07/12 — arquivos Markdown e commits identificados |
| Preparar o termo com aceite ou recusa, pendências, lições, transição e campo de assinatura | GPTI, com consolidação de Daniel | Até 07/12 — entrega acadêmica com a versão e a decisão disponíveis |

Cabe ao patrocinador decidir sobre a retirada formal dos itens pendentes mediante solicitação de mudança. Enquanto a decisão estiver pendente, valem os critérios originais e o aceite integral segue pendente. Se a retirada for recusada, registrar no termo os critérios que a entrega deixou de cumprir e a decisão de aceite ou recusa. O efeito em horas segue ND.

Para encerrar, falta comparar a entrega final com os objetivos do Termo de Abertura e cada pacote da EAP; registrar aceite/recusa e decisões sobre pendências; atualizar a situação final dos riscos e o desempenho das áreas; e consolidar lições com **fato, causa, tratamento e resultado**. Usaremos referências para os detalhes, sem transformar o termo em outro relatório extenso.

O termo também deve identificar versão, manual, arquivos finais, responsáveis pela transição acadêmica e liberação da equipe. Precisa de campo explícito **“Assine aqui para autorizar o encerramento do projeto”**. Conforme a aula, pode ser encaminhado sem assinatura, mas não será apresentado como formalmente encerrado enquanto aguarda essa autorização. Não acrescentamos implantação real ao escopo.

## Referências e evidências

- [Main verificada](https://github.com/cruzPatrick/ciclaPlus/tree/63bcdcfd14522e3c36ce6dc89c1da00b6f6c4367), [correção PR #5](https://github.com/cruzPatrick/ciclaPlus/pull/5) e [comparação com a revisão anterior](https://github.com/cruzPatrick/ciclaPlus/compare/5848b8e1bf613a1151ce5e830fe90b2afd2e757d...63bcdcfd14522e3c36ce6dc89c1da00b6f6c4367).
- [Plano v7](https://github.com/cruzPatrick/ciclaPlus/blob/63bcdcfd14522e3c36ce6dc89c1da00b6f6c4367/docs/plano-de-projetoV7.md), [Dicionário](https://github.com/cruzPatrick/ciclaPlus/blob/63bcdcfd14522e3c36ce6dc89c1da00b6f6c4367/docs/dicionario-eap.md) e [changelog](https://github.com/cruzPatrick/ciclaPlus/blob/63bcdcfd14522e3c36ce6dc89c1da00b6f6c4367/mudancas/changelog.md). O changelog não registra o PR #5; a evidência está no histórico e nos testes.
- [Regras de treino](https://github.com/cruzPatrick/ciclaPlus/blob/63bcdcfd14522e3c36ce6dc89c1da00b6f6c4367/backend/controllers/treinosController.js) e [regras de tempo](https://github.com/cruzPatrick/ciclaPlus/blob/63bcdcfd14522e3c36ce6dc89c1da00b6f6c4367/backend/controllers/temposController.js).
- [Aula de transição e encerramento](https://www.youtube.com/watch?v=snUWzJQxTUk), especialmente 24:56–25:21 (relatório final), 30:40–30:57 (campo de assinatura), 33:43–35:04 (documentos vivos e linha de base) e 38:11–38:18 (SR4).
- [SR1 e registro de envio pelo Teams](https://github.com/cruzPatrick/ciclaPlus/commit/e357fee89a0d6059e35a7eb359956383210a89c1).

**Arquivos que acompanham:** verificacao-eap.md detalha os 37 critérios. A pasta evidencias/atualizacao-2026-12-01 reúne os testes e capturas de 01/12. O arquivo evidencias/github-consulta-2026-12-03.json registra a consulta final e o relato da GPTI.
