# DIO Agent na prática

**Configuração do DIO Agent no Google Antigravity e uso das skills para estudar, praticar e planejar a carreira**

Entrega do Desafio de Projeto *DIO Agent na Prática: Skills para Estudar, Praticar e Planejar sua Carreira* (trilha CI&T Jornada GenAI). O projeto mostra o agente configurado em um harness e usado em três situações reais de estudo: entender um conceito, destravar um desafio de código e montar um plano de estudos.

## Sumário

- [Conceitos](#conceitos)
- [Configuração](#configuração)
- [Etapa 1: apresentação do agente](#etapa-1-apresentação-do-agente)
- [Etapa 2: explicar conceito](#etapa-2-explicar-conceito)
- [Etapa 3: destravar desafio](#etapa-3-destravar-desafio)
- [Etapa 4: plano de estudos](#etapa-4-plano-de-estudos)
- [Aprendizados](#aprendizados)

## Conceitos

| Termo | Significado |
|---|---|
| Agente de IA | Vai além de um chatbot: lê arquivos, planeja e executa passos para ajudar a chegar a um objetivo |
| Harness | Programa onde o agente roda. Aqui foi usado o Google Antigravity |
| Skill | Habilidade do agente, descrita em um guia passo a passo (`SKILL.md`). O agente escolhe a skill certa conforme o pedido |

## Configuração

| Item | Escolha |
|---|---|
| Harness | Google Antigravity |
| Modelo | Gemini (padrão do Antigravity) |
| Agente | [digitalinnovationone/dio-agent](https://github.com/digitalinnovationone/dio-agent) |

1. Instalei o Google Antigravity e entrei com a conta Google.
2. Baixei o repositório do DIO Agent pelo botão **Code > Download ZIP** e extraí a pasta `dio-agent-main`.
3. No Antigravity, criei um projeto em **Este computador** e adicionei a pasta `dio-agent-main`, que contém o `AGENTS.md`.
4. Ao abrir a pasta, o harness lê o `AGENTS.md` e o agente assume a persona de mentor de estudos da DIO, com acesso às skills da pasta `skills/`.

## Etapa 1: apresentação do agente

Para confirmar a configuração, perguntei: *"Quem é você e o que pode fazer por mim?"*

Antes de responder, o agente leu os arquivos `agent/persona.md`, `agent/knowledge/dio-platform.md` e `agent/knowledge/learning-experiences.md`. Depois se apresentou como mentor da DIO e listou as skills disponíveis: plano de estudos, destravar desafios, explicar conceitos, revisão de portfólio, caminho AI Builder e pesquisa atualizada.

<img src="prints/1-apresentacao.png" alt="Apresentação do DIO Agent no Antigravity" width="760">

## Etapa 2: explicar conceito

**Skill:** `explain-concept`

**Pedido:** *"Não entendi a diferença entre AUC e KS em modelos de classificação. Pode me explicar com uma analogia?"*

Escolhi um conceito que uso no meu [modelo de risco de crédito](https://github.com/Isabel828/modelo-risco-credito), para testar se a explicação ajudaria a apresentar essas métricas em uma entrevista.

O agente usou a analogia de um filtro de spam com notas de 0 a 100: a AUC olha o filme inteiro, a chance de um spam sorteado ter nota maior que um e-mail normal; o KS tira a foto do melhor momento, a maior distância entre os dois grupos em um único ponto de corte. Também alertou que nenhuma das duas é acurácia.

<img src="prints/2-explicar-conceito-1.png" alt="Pergunta sobre AUC e KS e início da explicação" width="760">

<img src="prints/2-explicar-conceito-2.png" alt="Analogia do filtro de spam para AUC e KS" width="760">

<img src="prints/2-explicar-conceito-3.png" alt="Engano comum entre AUC, KS e acurácia" width="760">

## Etapa 3: destravar desafio

**Skill:** `unblock-challenge`

**Problema:** consulta SQL (MySQL) que mostre o faturamento total por mês, apenas dos meses acima de 10 mil, a partir da tabela `vendas (id, data_venda, valor)`.

A skill não entregou a resposta pronta. A conversa seguiu em passos:

| Passo | Pergunta ou dica do agente | Minha resposta |
|---|---|---|
| 1 | Pediu a estrutura da tabela e a tentativa inicial | Enviei `SELECT data_venda, SUM(valor) FROM vendas` |
| 2 | Qual cláusula agrupa linhas com algo em comum? | `GROUP BY`, e percebi que `data_venda` agruparia por dia, não por mês |
| 3 | Alertou que agrupar só pelo mês juntaria anos diferentes e perguntou o banco | MySQL, agrupando por ano e mês |
| 4 | Indicou `YEAR()` e `MONTH()` e pediu a consulta atualizada | Consulta agrupada por ano e mês, perguntando como filtrar os acima de 10 mil |

Consulta construída até o passo 4:

```sql
SELECT YEAR(data_venda) AS ano, MONTH(data_venda) AS mes, SUM(valor) AS faturamento
FROM vendas
GROUP BY YEAR(data_venda), MONTH(data_venda)
```

<img src="prints/3-destravar-desafio-1.png" alt="Pedido de ajuda com a consulta SQL" width="760">

<img src="prints/3-destravar-desafio-2.png" alt="Dica sobre agrupar por ano e mês" width="760">

<img src="prints/3-destravar-desafio-3.png" alt="Funções YEAR e MONTH e consulta atualizada" width="760">

## Etapa 4: plano de estudos

**Skill:** `study-plan`

**Pedido:**

```
Quero montar um plano de estudos.
- Meu objetivo: conseguir vaga de analista ou cientista de dados júnior
- O que quero fazer na DIO: trilha CI&T Jornada GenAI
- O que já tenho: Python, SQL e Power BI em projetos reais; quero aprofundar SQL e análise de negócio
- Meu nível hoje: intermediário
- Tempo disponível: 1 hora por dia, de segunda a sexta
```

Antes de responder, o agente leu o guia da skill e os arquivos sobre a plataforma e pesquisou no site da DIO os módulos do bootcamp. Ele avisou que a trilha é focada em IA generativa, prompts e agentes, e não em SQL. Por isso dividiu a semana em duas partes: segunda a quarta no bootcamp, quinta e sexta em SQL e análise de negócio.

| Semana | Bootcamp (seg a qua, 3 h) | SQL e negócio (qui e sex, 2 h) | Marco |
|---|---|---|---|
| 1 | Módulo 1: IA e agentes | `GROUP BY`, `HAVING` e `JOIN` com perguntas de negócio | 5 consultas com pergunta, query e conclusão |
| 2 | Módulo 2: prompt e contexto | CTEs e subconsultas | Modelo de prompt que transforma perguntas vagas em métricas e consultas |
| 3 | Módulo 3: assistente de IA | Funções de janela (`ROW_NUMBER`, `RANK`, `LAG`, soma acumulada) | Consultas de crescimento mês a mês e ranking documentadas |
| 4 | Módulo 4: da spec ao code review | Mini projeto de análise no GitHub | Trilha concluída e projeto pronto para entrevistas |

Total: 4 semanas, 20 horas. O agente deixou claro que a duração é uma estimativa, porque não encontrou a carga horária exata da trilha.

<img src="prints/4-plano-de-estudos-1.png" alt="Pedido do plano de estudos e resposta do agente" width="760">

## Aprendizados

- O agente é o mesmo em qualquer harness: o comportamento vem dos arquivos `AGENTS.md`, da persona e das skills, não do programa onde ele roda.
- Skills tornam o comportamento previsível. Na etapa de SQL, a skill seguiu o próprio guia: entendeu o problema, pediu a tentativa e deu dicas graduais em vez de entregar a consulta.
- O agente foi honesto sobre os limites: no plano de estudos, avisou que a trilha não cobre SQL e que a duração era estimada, em vez de inventar.
- Quanto mais contexto no pedido (objetivo, nível, tempo disponível, estrutura da tabela), mais útil a resposta.

## Licença

Conteúdo sob a licença MIT. O DIO Agent é um projeto da [DIO](https://github.com/digitalinnovationone/dio-agent).

## Autora

**Isabel Conceição Sousa** · [LinkedIn](https://www.linkedin.com/in/isabel-sousa-49b588197/) · [GitHub](https://github.com/Isabel828)
