# Análise de Qualidade (QA): Encaixe acima do limite de reservas

> **Portfólio de QA · Rafael Silva** · [LinkedIn](https://www.linkedin.com/in/rafaelsilva-qa) · [GitHub](https://github.com/Rafael-Silva-13)
>
> Estudo de caso real de QA, do requisito à aprovação em produção: análise do ticket, regras de negócio, critérios de aceite, 14 casos de teste, matriz de rastreabilidade, regressão, testes exploratórios e indicadores de qualidade. Dados de clientes, lojas e ambientes anonimizados.

**Destaques:** 100% dos critérios de aceite cobertos · 8 de 14 casos automatizados (Selenium, E2E) · suíte de 45 testes com 97,8% de aprovação · 1 defeito encontrado antes da publicação · 0 defeitos vazados para produção na entrega.

**Ferramentas e técnicas:** Java · Selenium WebDriver · JUnit · Page Object Model · BDD/critérios de aceite · particionamento de equivalência e valor limite · testes exploratórios com charters · métricas de qualidade.


08/12/2026 · Rafael Silva

## Contexto do ticket

O ticket pede que a reserva continue possível quando o dia esgota, aceitando cerca de 10 pessoas além do limite sem remover o limite. A funcionalidade foi entregue como "Encaixe" e testada em ambiente local e de homologação em 08/12/2026.

**Produto:** sistema web de gestão de uma rede de restaurantes temáticos infantis com 2 lojas (agenda de reservas, lotação, caixa e resultados). Nomes de clientes, lojas e ambientes foram anonimizados para este portfólio.

**Fontes analisadas**

| Fonte | Conteúdo usado | Tipo |
|---|---|---|
| Pedido do dono do produto (PO) | "Uma data esgotou, precisava de uma quantidade extra. Quero deixar o limite, mas não restringir o agendamento: poderia permitir umas 10 pessoas a mais." | Requisito original |
| Proposta do time, respondida pelo PO | PO escolheu "encaixe de até 10 pessoas, fixo" entre duas opções (fixo, sem mudança de banco; ou ajustável por loja em Configurações) | Decisão |
| Regra existente de lotação | Limite do dia = lotação física do espaço × % para reserva do dia da semana | Documento do sistema |
| Matriz de acessos | Só perfis com permissão "lançar reservas" (comercial, gerentes, admin) criam e editam reservas | Documento do sistema |
| Lista de defeitos de Reservas (D01–D10) | Defeitos abertos que afetam o mesmo fluxo (envio duplicado, lotação reduzida) | Histórico de QA |

**Informação ausente:** o ticket não tem critérios de aceite escritos pelo PO. Os critérios abaixo (CA) vêm da proposta do time que o PO aceitou ao escolher a opção; cada um está marcado como "a confirmar" quando o PO não falou dele explicitamente.

## Objetivo, regras, pré-condições e dependências

**Objetivo:** permitir que o comercial aceite poucas pessoas acima do limite do dia, de forma consciente e visível, sem perder o controle de lotação.

**Requisito (R1):** quando o dia esgota, aceitar até cerca de 10 pessoas a mais sem remover o limite. Origem: pedido do PO. Decisão: valor fixo de 10.

**Regras de negócio**

| ID | Regra | Origem | Status |
|---|---|---|---|
| RN01 | O limite do dia continua valendo; o encaixe é uma exceção e não muda o limite | R1 ("deixar o limite") | Confirmada |
| RN02 | O excedente máximo é de 10 pessoas, fixo, somando todas as reservas do dia do espaço | R1 + decisão do PO | Confirmada ("até 10, fixo"); a soma por dia é interpretação do time |
| RN03 | A reserva só vira encaixe com confirmação explícita ("Fazer como encaixe") | Proposta aceita | A confirmar com o PO |
| RN04 | O encaixe nunca ultrapassa a lotação física do espaço | Proposta aceita | A confirmar |
| RN05 | Só quem lança reservas (comercial, gerentes, admin) faz encaixe | Proposta aceita + matriz de acessos | A confirmar |
| RN06 | Acima de 10 pessoas além do limite, a reserva é recusada | R1 ("umas 10") | Confirmada |
| RN07 | Encaixe aparece como selo na reserva, no dia da agenda e no termômetro ("lotado +N") | Proposta aceita | A confirmar |
| RN08 | O histórico registra que a reserva foi feita como encaixe e quantas pessoas passaram | Proposta aceita | A confirmar |
| RN09 | Evento fechado não usa encaixe (o limite dele é a lotação inteira) | Regra existente de evento | Confirmada pelo sistema |

**Critérios de aceite derivados**

| ID | Critério | Regras |
|---|---|---|
| CA01 | Dado um dia com X lugares livres, ao reservar X+1 a X+10 pessoas, o sistema avisa quantas passam e oferece "Fazer como encaixe" | RN01, RN02, RN03 |
| CA02 | Sem marcar "Fazer como encaixe", a reserva não é gravada | RN03 |
| CA03 | Marcando, a reserva é gravada e o dia passa do limite em N | RN02 |
| CA04 | Com X+11 ou mais, a reserva é recusada e não aparece a opção de encaixe | RN06 |
| CA05 | O encaixe não é oferecido quando a soma passa da lotação física | RN04 |
| CA06 | Perfis sem permissão de lançar não fazem encaixe | RN05 |
| CA07 | Agenda mostra "Encaixe +N" na reserva e "N em encaixe" no dia; termômetro mostra "lotado +N" | RN07 |
| CA08 | O histórico mostra "como encaixe (+N acima do limite do dia)" | RN08 |

**Pré-condições**

- Espaço ativo com lotação física e % para reserva configurados para o dia da semana.
- Usuário autenticado com permissão de lançar reservas na loja do espaço.
- Dia não encerrado pela gerência e data futura (ou hoje antes da abertura).

**Dependências**

- Cálculo de lotação do dia (limite = lotação × % do dia; reservas "a confirmar", "confirmada" e "chegou" ocupam lugar).
- Regras de evento fechado (não entra na conta do dia) e de reserva no mesmo dia.
- Telas que leem a lotação: agenda (dia e semana), termômetro, histórico e auditoria.
- Sem mudança de banco: o selo "Encaixe" é calculado na hora, pela ordem de criação das reservas do dia.

## Ambiguidades, riscos e impacto na jornada

A maior ambiguidade é o alcance dos "10 a mais": por dia, por espaço, por loja ou por reserva. O time implementou 10 por dia e por espaço, somando todas as reservas; isso precisa de confirmação do PO.

**Ambiguidades e informações ausentes (perguntas ao PO)**

| ID | Pergunta | Interpretação atual | Impacto se errada |
|---|---|---|---|
| A01 | Os 10 valem por dia e espaço, por loja ou por reserva? | Por dia e espaço, somando reservas | Loja com 2 espaços pode receber até 20 a mais |
| A02 | Quem pode fazer encaixe? | Quem lança reservas (comercial, gerentes, admin) | Comercial pode lotar sem aval do gerente |
| A03 | Encaixe vale ao reabrir uma reserva ("Não veio" → "Confirmada") ou ao editar para mais pessoas? | Editar oferece encaixe; reabrir status, não | Reabertura num dia lotado é bloqueada sem opção |
| A04 | Se uma reserva antiga do dia for cancelada, o selo "Encaixe" deve mudar de reserva? | Sim: o selo é recalculado pela ordem de criação | Selo some ou passa a outra reserva, confundindo a equipe |
| A05 | O encaixe precisa de aviso a alguém (gerente, cozinha)? | Não há aviso | Loja descobre a superlotação só no dia |
| A06 | Os relatórios e o dashboard devem separar encaixes? | Não separam | Indicador de lotação acima de 100% sem explicação |
| A07 | Crianças contam no encaixe? | Sim, como no limite (adultos + crianças) | Divergência com a contagem da loja |
| A08 | O valor 10 pode mudar por loja no futuro? | Fixo no código | Mudar exige nova versão do sistema |

**Riscos e impactos**

| ID | Risco | Probabilidade | Impacto | Mitigação / teste |
|---|---|---|---|---|
| RK01 | Superlotação real (segurança, atendimento) se o encaixe passar da lotação física | Baixa | Alto | RN04 + CT05 |
| RK02 | Encaixe feito sem querer (clique no aviso) | Média | Médio | Caixa de confirmação explícita (CT02) |
| RK03 | Dois comerciais encaixam ao mesmo tempo e o dia passa de 10 a mais | Baixa | Médio | Não coberto: concorrência na checagem de lotação (exploratório EX03) |
| RK04 | Mensagem de lotação mudou e quebra integrações ou testes que comparam o texto exato | Alta | Baixo | Regressão RG03 (ocorreu: 1 teste antigo quebrou e foi ajustado) |
| RK05 | Selo calculado (sem coluna no banco) muda depois de cancelamentos | Média | Baixo | A04 + CT12 |
| RK06 | Totais "lotado" em telas que limitam a barra a 100% escondem o excedente | Média | Baixo | CT09, exploratório EX02 |

**Impacto na jornada do usuário**

- **Comercial:** antes recebia "lotado" e perdia a venda; agora recebe a quantidade que passa e decide. Um clique a mais (confirmar) no caso de exceção.
- **Gerente / loja:** vê "N em encaixe" no dia e "lotado +N" no termômetro; precisa entender que o dia está acima do planejado.
- **Recepção no dia:** mais clientes que o limite; sem aviso prévio além da agenda (A05).
- **Marketing / resultados:** números de pessoas reservadas podem passar do limite sem marcação própria (A06).

## Casos de teste

São 14 casos: 8 de prioridade alta, 4 média e 2 baixa. Oito já estão automatizados (Selenium, ponta a ponta); os demais pedem execução manual ou ainda não têm automação.

**Massa de teste**

| ID | Massa | Como obter |
|---|---|---|
| M01 | Espaço com lotação 80 e 70% para reserva (limite 56) | Base de teste local recriada a cada execução |
| M02 | Dia futuro (+23 dias) com X lugares livres lidos do termômetro | Calculado no teste, evita depender de dados fixos |
| M03 | Espaço pequeno (lotação 10, 100% para reserva) para testar o teto físico | Criar em Configurações, nome com "(teste)" |
| M04 | Usuários: Comercial, Gerente de Loja, Caixa, Loja e Agência | Cadastro pela tela de Acessos, nome com "(teste)" |
| M05 | Reservas de cliente com nome único por execução ("E2E Encaixe <sufixo>") | Sufixo aleatório, evita colisão entre execuções |

**Cenários positivos e negativos**

| ID | Cenário | Tipo | Prioridade | Execução | Massa | Resultado esperado | CA |
|---|---|---|---|---|---|---|---|
| CT01 | Reservar X+6 em dia com X livres | Positivo | Alta | Automatizado | M01, M02, M05 | Aviso "Passa do limite em 6 pessoas" e caixa "Fazer como encaixe (+6)" | CA01 |
| CT02 | Enviar X+6 sem marcar a caixa | Negativo | Alta | Automatizado | M02 | Reserva não gravada, aviso continua | CA02 |
| CT03 | Marcar a caixa e salvar | Positivo | Alta | Automatizado | M02 | "Reserva criada"; dia com X+6 de X | CA03 |
| CT04 | Reservar X+11 | Negativo | Alta | Automatizado | M02 | "Só restam X lugares", sem caixa de encaixe | CA04 |
| CT05 | Encaixe que passaria da lotação física (espaço 10/100%, 8 reservados, pedir 5) | Negativo | Alta | Manual (automatizar) | M03 | Recusa, sem caixa de encaixe | CA05 |
| CT06 | Usuário Loja ou Caixa tenta criar reserva | Negativo | Alta | Automatizado (já coberto pelo teste de perfis) | M04 | Sem botão "Nova reserva"; chamada direta recusada | CA06 |
| CT07 | Selo na agenda e no dia após o encaixe | Positivo | Alta | Automatizado | M02 | "Encaixe +6" na reserva e "6 em encaixe" no dia | CA07 |
| CT08 | Histórico da reserva | Positivo | Alta | Manual | M02 | "Criou a reserva… como encaixe (+6 acima do limite do dia)" | CA08 |
| CT09 | Termômetro (semana e mês) do dia com encaixe | Positivo | Média | Automatizado (semana) / Manual (mês) | M02 | "lotado +6" nas duas vistas | CA07 |
| CT10 | Limite exato: reservar X (sem passar) | Positivo / borda | Média | Automatizado (teste de lotação existente) | M01 | Grava sem aviso de encaixe | CA01 |
| CT11 | Borda X+10 e segundo encaixe que soma 11 no dia | Borda | Média | Manual (automatizar) | M02 | X+10 aceita como encaixe; reserva seguinte de 1 pessoa recusada | CA01, CA04 |
| CT12 | Cancelar a reserva mais antiga do dia com encaixe | Exploratório guiado | Média | Manual | M02 | Selo some ou muda conforme A04; lotação volta ao limite | CA07 |
| CT13 | Editar uma reserva para mais pessoas num dia lotado | Positivo | Baixa | Manual | M02 | Oferece encaixe igual à criação | CA01 |
| CT14 | Evento fechado num dia lotado | Negativo | Baixa | Manual | M01 | Evento segue sua regra (lotação inteira), sem caixa de encaixe | RN09 |

**Por que manual ou automatizado:** casos estáveis, de regra e de alto valor (CT01–CT04, CT06, CT07, CT10) ficam na suíte de regressão. CT05 e CT11 são candidatos diretos à automação. CT08, CT12 e CT13 dependem de leitura humana do texto ou de uma decisão ainda aberta (A03, A04).

## Matriz de rastreabilidade

Todo critério de aceite tem pelo menos um caso de teste; CA05 e CA08 ainda dependem só de execução manual.

| Requisito | Regra | Critério | Casos | Execução | Evidência |
|---|---|---|---|---|---|
| R1 | RN01, RN02, RN03 | CA01 | CT01, CT10, CT11, CT13 | Autom. + manual | Print do aviso e da caixa; log do teste |
| R1 | RN03 | CA02 | CT02 | Autom. | Log: reserva não gravada |
| R1 | RN02 | CA03 | CT03 | Autom. | Print "Reserva criada"; agenda do dia |
| R1 | RN06 | CA04 | CT04, CT11 | Autom. + manual | Print da recusa sem caixa |
| R1 | RN04 | CA05 | CT05 | Manual | Print da recusa no espaço pequeno |
| R1 | RN05 | CA06 | CT06 | Autom. | Log do teste de perfis; registro de acesso negado |
| R1 | RN07 | CA07 | CT07, CT09, CT12 | Autom. + manual | Prints da agenda e do termômetro |
| R1 | RN08 | CA08 | CT08 | Manual | Print do histórico da reserva |
| Regra existente | RN09 | — | CT14 | Manual | Print do evento num dia lotado |

## Regressão, testes exploratórios e evidências

A mudança mexe na checagem de lotação, que é usada na criação, na edição e na mudança de status das reservas; por isso a regressão cobre os três caminhos.

**Cenários de regressão**

| ID | Área | O que confirmar | Execução |
|---|---|---|---|
| RG01 | Lotação comum | Reserva dentro do limite grava sem aviso | Automatizado |
| RG02 | Mudança de status | "Não veio" → "Confirmada" num dia lotado continua recusado | Automatizado |
| RG03 | Mensagens de lotação | Textos "Só restam X lugares" e "já está lotado" seguem no início da mensagem | Automatizado (1 teste antigo ajustado) |
| RG04 | Evento fechado | Evento não entra na lotação do dia nem recebe encaixe | Automatizado |
| RG05 | Permissões | Loja, Caixa e Agência não criam reserva | Automatizado |
| RG06 | Agenda e termômetro | Contagens "X/Y" do dia e da semana sem encaixe continuam iguais | Automatizado |
| RG07 | Edição sem aumento | Editar telefone ou observação não passa de novo pela lotação | Automatizado |

**Charters de teste exploratório (30 min cada)**

- **EX01** · Explorar o aviso de encaixe com valores de borda (X+1, X+10, X+11, X+0), mudando pessoas depois do aviso, para descobrir se a caixa fica com valor antigo.
- **EX02** · Explorar as telas que leem a lotação (agenda semana, termômetro mês, dashboard, resultados) com um dia acima do limite, para descobrir barras ou percentuais que escondem o excedente.
- **EX03** · Explorar dois usuários fazendo encaixe no mesmo dia ao mesmo tempo, para descobrir se o dia passa de 10 a mais.
- **EX04** · Explorar no celular (375 px) o aviso e a caixa de encaixe, para descobrir texto cortado ou botão fora da tela.
- **EX05** · Explorar cancelamentos, remarcações e troca de espaço de reservas de um dia com encaixe, para descobrir selos errados ou contagem que não volta.

**Evidências para aprovação**

- Relatório da suíte automatizada com data, versão (commit) e resultado por teste.
- Prints dos casos manuais (CT05, CT08, CT11–CT14) com data, ambiente e usuário.
- Prints do aviso, da caixa, do selo e do termômetro no ambiente de homologação.
- Lista de defeitos abertos e decisão do PO sobre as ambiguidades A01–A08.
- Confirmação de que nenhum dado de teste foi criado em produção.

## Execução e indicadores de qualidade

A funcionalidade foi aprovada para produção em 08/12/2026 com 19 de 19 testes de Reservas passando e conferência em homologação dos casos CT01, CT03, CT07 e CT09. Um defeito da própria entrega foi achado pelos testes e corrigido antes da publicação.

**Histórico das execuções**

| Execução | Suítes | Testes | Passaram | O que as falhas revelaram |
|---|---|---|---|---|
| 1ª (local) | Reservas | 19 | 17 | 1 defeito real: o aviso "N em encaixe" comparava a soma das lotações de todos os espaços, não a de cada espaço; 1 teste antigo comparava a mensagem de lotação inteira |
| 2ª (local) | Reservas + Page Objects + Risco/API | 40 | 35 | 4 defeitos antigos já registrados; 1 asserção do teste novo mal escrita |
| 3ª (local) | Reservas | 19 | 19 | — |
| Homologação | Roteiro guiado | 5 verificações | 5 | — (CT04 não repetido em homologação) |

**Indicadores**

| Indicador | Valor | Como foi calculado |
|---|---|---|
| Test Coverage (critérios) | 100% | 8 de 8 critérios de aceite com pelo menos 1 caso de teste |
| Automation Coverage | 57% dos casos; 75% dos critérios | 8 de 14 casos automatizados; 6 de 8 critérios com teste automatizado |
| Pass Rate | 95,6% → 97,8% | Rodada de correções: 43 de 45 na 1ª execução; 44 de 45 após repetir o teste instável |
| Fail Rate | 4,4% → 2,2% | 2 de 45, depois 1 de 45 (defeito intermitente D10) |
| Flaky Test Rate | 4,4% | 2 de 45 testes mudaram de resultado sem mudança de código (troca de loja no celular; carregamento do seletor de lojas) |
| Defect Density | 10 defeitos no módulo Reservas | Campanha de QA de 05/12/2026; falta o tamanho do código (linhas ou pontos de função) para expressar por KLOC |
| Defect Leakage | 0 do encaixe até 08/12/2026 | Defeitos achados em produção ÷ total; janela de observação ainda curta |
| Defect Reopen Rate | 11% | 1 de 9 defeitos dados como corrigidos voltou (D10, troca de loja) |
| MTTR (resolução) | ~3 dias | Defeitos D03–D09: abertos em 05/12 e corrigidos em 08/12/2026; o defeito da entrega foi corrigido no mesmo dia |

**Aprendizados para o portfólio**

- O teste automatizado de ponta a ponta achou um defeito que a revisão de código não viu (lojas com mais de um espaço).
- Comparar mensagens inteiras deixa os testes frágeis; conferir o início da mensagem e os dados reduz manutenção.
- Massa calculada na hora (lugares livres lidos da tela) evita falhas por dados de outras execuções.
- Requisito curto ("umas 10 a mais") gerou 8 perguntas; registrá-las antes de testar evita retrabalho.
