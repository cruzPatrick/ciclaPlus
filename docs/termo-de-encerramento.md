# Termo de Encerramento do Projeto Cicla+

**Grupo F · GPTI · 04/12/2026**  
**Situação:** para decisão do patrocinador.

O Cicla+ é um protótipo acadêmico para encontrar parceiros de treino e organizar atividades de ciclismo, com registro de tempos, confrontos e rankings. Este termo compara a entrega com o Termo de Abertura, o Plano v7 e a EAP. Usa o SR4 com corte em **03/12/2026** e a premissa registrada em **04/12** de que a PSW encerrou as atividades. A referência da entrega é a `main` no commit **63bcdcf**, testado em **01/12** e conferido no GitHub em **03/12**. [Versão avaliada](https://github.com/cruzPatrick/ciclaPlus/tree/63bcdcfd14522e3c36ce6dc89c1da00b6f6c4367)

## 1. Planejado e entregue

| Marco ou critério | Planejado | Entregue ou verificado |
|---|---|---|
| Documentação de M1 | Business Case, Termo de Abertura, Plano e Dicionário da EAP até **05/10**. | Os quatro documentos estão disponíveis. A entrega da AV1 consta como verificada no SR4. |
| Frontend de M1 | Até **06/10**, demonstrar os 15 casos nos perfis Ciclista e Equipe com dados fictícios e `json-server` local. | O frontend roda localmente e os testes demonstraram parte dos fluxos. A cobertura dos 15 casos e o registro do aceite de M1 seguem pendentes. |
| Regras e coerência | Verificar Match, treino, percurso, tempo e resultado durante a demonstração. | Treino individual e Chat respeitaram o Match recíproco nos testes da API. O Cronômetro simulado validou o percurso, e o tempo persistiu após reinício. A integração da interface de Descoberta e Chat e a pontuação de confronto no ranking geral seguem pendentes. |
| Backend e integração de M2 | API Express, persistência em MongoDB e fluxos integrados. Demonstração da PSW em **10/11** e aceite interno planejado para **30/11**. | A API, a persistência e parte das integrações foram verificadas. Passeios e Consultorias seguem sem rotas na API. Os dois marcos passaram sem registro disponível de demonstração integral ou aceite. |

A GPTI informou a aprovação do escopo de M2, que ainda aparece como extensão condicionada nos documentos da linha de base. O registro formal dessa decisão segue para conferência do patrocinador. O prazo acadêmico é **07/12**. [Termo de Abertura](https://github.com/cruzPatrick/ciclaPlus/blob/63bcdcfd14522e3c36ce6dc89c1da00b6f6c4367/docs/termo-de-abertura.md) · [Plano v7](https://github.com/cruzPatrick/ciclaPlus/blob/63bcdcfd14522e3c36ce6dc89c1da00b6f6c4367/docs/plano-de-projetoV7.md)

## 2. Desempenho no corte do SR4

- **Escopo e qualidade.** Dos 37 pacotes da EAP, **8 passaram, 14 falharam e 15 ficaram sem demonstração completa**. A suíte do backend teve 81 testes aprovados. O resultado de cada pacote está na matriz de verificação.
- **Prazo.** No corte de 03/12, haviam passado 23 dias desde o marco de demonstração da PSW e 3 desde a data planejada do aceite interno. A data efetiva de conclusão técnica permanece sem registro.
- **Custo e recursos.** Valor planejado de **281 h** e valor agregado de **118 h**, com IDP de **0,4199** sob a regra 0/100. A taxa do plano é acadêmica. Os apontamentos disponíveis somam **6h12**. O custo real total, o desempenho de custo e o saldo de reservas seguem sem apuração completa.
- **Partes interessadas e comunicações.** A GPTI recebeu a confirmação de término da PSW. Os SR2 e SR3 constam como entregues e seus arquivos ainda estavam ausentes da `main` consultada em 03/12. A cadência de reuniões prevista ficou sem comprovação completa.

<!-- pagina -->

## 3. Pendências da EAP para decisão

O quadro reúne os **29 pacotes pendentes** no SR4. Os IDs identificam os critérios que o professor pode consultar na [matriz de verificação da EAP](../status-report-4-revisado/verificacao-eap.md). Um mesmo problema pode afetar mais de um pacote. [Dicionário da EAP](https://github.com/cruzPatrick/ciclaPlus/blob/63bcdcfd14522e3c36ce6dc89c1da00b6f6c4367/docs/dicionario-eap.md)

| Grupo da EAP | Falhou | Não demonstrado | O que ficou pendente na entrega |
|---|---|---|---|
| 1.1 Gestão | — | 1.1.1, 1.1.2, 1.1.3, 1.1.4 | Registro formal de M2, decisões de mudança, aceite dos marcos e comprovação completa de horas, custos e comunicações. |
| 1.2 Requisitos e desenho | 1.2.3, 1.2.5 | 1.2.2, 1.2.4 | Roteiro e rastreabilidade dos 15 casos, coerência dos estados entre telas e decisão sobre limites e extras. |
| 1.3 Base técnica e dados | 1.3.2, 1.3.3, 1.3.4 | — | Estado entre confronto e ranking, dados de Passeios no mock e menus do perfil Equipe. |
| 1.4 Frontend M1 | 1.4.1, 1.4.2, 1.4.3, 1.4.6, 1.4.7 | 1.4.4 | Menus de Equipe, efeito do Boost, Passeios, fluxo integrado das atividades e de confronto com o ranking, e demonstração completa de M1. |
| 1.5 Backend M2 | 1.5.3, 1.5.5 | 1.5.2, 1.5.8 | API de Passeios e Consultorias, pontuação integrada ao ranking, persistência completa e cobertura dos critérios nos testes. |
| 1.6 Integração M2 | 1.6.1, 1.6.3 | 1.6.2, 1.6.4, 1.6.5 | Descoberta, Chat e Confrontos ainda usam o mock. Faltam evidência de ponta a ponta, roteiro completo e registro de demonstração e aceite. |
| 1.7 Verificação e encerramento | — | 1.7.1, 1.7.2, 1.7.4 | Consolidar resultados e limitações, registrar as decisões do patrocinador e arquivar as versões finais. |

### Encaminhamento ao patrocinador

A versão avaliada é a entrega final da PSW. A GPTI recomenda **manter o aceite integral pendente** até o professor decidir sobre os critérios acima. Para cada item cuja retirada de escopo for aprovada, registrar o ID, a justificativa, a decisão e a data em solicitação de mudança. Os demais itens continuam na linha de base com o resultado da verificação. A GPTI conclui os registros e o arquivo que estão sob sua responsabilidade.

As mudanças **M01** (GPS e mapa externo), **M02** (extras de relacionamento), **M03** (reprogramação de M2 para 24/11) e **M04** (extras de perfil e exclusão de conta) seguem sem decisão registrada. O impacto em horas segue indisponível. Para decidir sobre os extras e a reprogramação, consultar o [SR4 que acompanha este termo](../status-report-4-revisado/status-report-4.md).

<!-- pagina -->

## 4. Riscos, lições e transição

**Riscos.** O SR4 registrou cinco riscos ocorridos (RT01, RT02, RT03, RG01 e RG03) e três em aberto (RT04, RG02 e RG04). As correções de treino e percurso reduziram parte dos problemas técnicos. A GPTI registra no encerramento o tratamento dado aos efeitos restantes, em especial as limitações da demonstração e os desvios de prazo. O consumo de contingência ficou sem comprovação.

**Lições da execução.**

- **Acompanhar o trabalho da PSW em um canal dedicado.** As conversas ajudaram a reunir o código na `main` e a confirmar o fim do trabalho. Para identificar a versão entregue e o que estava pronto, a GPTI precisou conferir o repositório e cruzar os resultados dos testes. Em próximos projetos, combinar um canal entre GPTI e PSW e uma atualização breve e regular sobre o que ficou pronto, o que está em andamento e o que está impedindo o avanço.
- **Combinar o apontamento de horas desde o início.** Os registros disponíveis cobriram parte do esforço e não permitiram distribuir todas as horas por atividade. A GPTI consolidou as 6h12 informadas e deixou o custo real total em aberto. Na próxima execução, combinar com a PSW um registro semanal simples por pessoa e atividade e revisar a cobertura a cada relatório.
- **Validar com a PSW o que cabe no escopo.** A EAP previa pacotes de integração e critérios que a versão final atendeu apenas em parte. A GPTI registrou essas diferenças na matriz para decisão do patrocinador. Em próximos projetos, revisar com a PSW, antes de fechar a EAP, quais entregas a equipe consegue assumir no prazo e como cada critério será demonstrado. Se a capacidade ou a entrega prevista mudar, registrar e encaminhar a mudança assim que a diferença aparecer.

**Transição e arquivo.** A entrega é o protótipo local com dados fictícios, código e manuais no commit avaliado. Daniel consolida o termo, Rafael Voigt registra a decisão do professor e Bernardo organiza o arquivo final. O repositório guarda os documentos de planejamento e o SR1. O SR4 e a matriz acompanham este termo. Os SR2 e SR3, já entregues, aguardam publicação na `main` segundo a consulta de 03/12. A liberação formal da equipe fica registrada na data de autorização do encerramento. [Manual do projeto](https://github.com/cruzPatrick/ciclaPlus/blob/63bcdcfd14522e3c36ce6dc89c1da00b6f6c4367/README.md) · [Documentos no repositório](https://github.com/cruzPatrick/ciclaPlus/tree/63bcdcfd14522e3c36ce6dc89c1da00b6f6c4367/docs)

## 5. Decisão e assinatura do patrocinador

**Decisão sobre a entrega**

- [ ] Aceitar a entrega com as ressalvas e mudanças registradas abaixo.
- [ ] Recusar o aceite integral e registrar os critérios pendentes abaixo.

**Pacotes, mudanças aprovadas e justificativa da decisão**

________________________________________________________________________________

________________________________________________________________________________

________________________________________________________________________________

**Assine aqui para autorizar o encerramento do projeto.**

**Assinatura** _____________________________________ **Data** ____ / ____ / ________

**Prof. Diogo Mendonça · Patrocinador acadêmico**
