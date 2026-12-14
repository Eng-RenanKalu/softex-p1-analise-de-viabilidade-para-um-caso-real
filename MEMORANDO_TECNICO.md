# Memorando Técnico — Análise de Viabilidade de IA no Atendimento Estudantil

**Projeto:** P1 — Análise de Viabilidade para um Caso Real  
**Marco atual:** Nível Básico (`p1-basico`)  
**Pergunta motriz:** *Esse problema deveria realmente ser resolvido com inteligência artificial?*

---

## 1. Resumo Executivo
*(Seção a ser consolidada no Nível Avançado após a conclusão dos testes comparativos e da análise de riscos.)*

**Síntese preliminar (Nível Básico):** A decomposição inicial das seis atividades propostas pela instituição mostra que a decisão sobre utilizar Inteligência Artificial não pode ser tomada em bloco. Cada tarefa apresenta natureza e nível de risco distintos: enquanto atividades de roteamento podem ser resolvidas com regras determinísticas simples e decisões acadêmicas/financeiras exigem controle integralmente humano, o envio automático de respostas simples — inicialmente candidato ao uso de LLM — já revelou, nos primeiros testes, risco de presunção/alucinação de informações institucionais mesmo em respostas aparentemente bem escritas.

---

## 2. Análise das Funcionalidades

### 2.1 Decomposição das Atividades Propostas
Antes de propor soluções ou escrever prompts, a demanda da instituição foi decomposta nas seis atividades originais, classificando a natureza predominante de cada uma:

| # | Atividade Proposta | Natureza Predominante | Selecionada para Aprofundamento? |
| :-: | :--- | :--- | :---: |
| 1 | Classificar mensagens por assunto | Interpretação de linguagem | Não |
| 2 | Identificar a prioridade da solicitação | Interpretação de linguagem | Não |
| 3 | Encaminhar a mensagem ao setor responsável | Aplicação de regra | **Sim (Alternativa mais simples)** |
| 4 | Produzir um rascunho de resposta | Geração de texto | Não |
| 5 | Enviar automaticamente respostas consideradas simples | Interpretação de linguagem e decisão | **Sim (Candidata a LLM)** |
| 6 | Apoiar decisões sobre revisão de nota, concessão de benefício financeiro ou aplicação de medidas acadêmicas | Decisão e consulta a informação | **Sim (Decisão de alto impacto)** |

---

### 2.2 Aprofundamento das Funcionalidades Selecionadas

#### Funcionalidade A — Enviar automaticamente respostas consideradas simples *(Candidata a LLM)*
* **Objetivo:** Responder de forma imediata e automatizada a dúvidas frequentes e padronizadas dos estudantes, reduzindo a fila da equipe de atendimento.
* **Qual é a entrada?** A mensagem em texto livre enviada pelo estudante (podendo conter dúvidas diretas sobre prazos, acesso ao AVA ou documentos, mas também informações incompletas ou múltiplos assuntos misturados).
* **Qual resultado é esperado?** Para dúvidas realmente simples e padronizadas, o envio imediato de uma resposta clara e correta; para dúvidas complexas ou fora do padrão, o bloqueio do envio automático e o encaminhamento para a equipe humana.
* **Um LLM é adequado para essa tarefa?** Parcialmente. Ele é capaz de interpretar linguagem natural e redigir respostas, mas **enviar automaticamente** sem supervisão envolve risco, pois o modelo pode julgar mal o que é "simples" ou inventar informações institucionais.
* **Que erros o modelo poderia cometer?**
  * *Falso positivo:* classificar uma pergunta complexa como simples e responder automaticamente sem análise humana.
  * *Falso negativo:* classificar uma pergunta simples como complexa e encaminhar sem necessidade para a equipe.
  * *Alucinação:* mesmo em uma pergunta simples, inventar prazos, regras, nomes de menus ou links que não existem na instituição.
* **Qual seria o impacto desses erros?** De médio a alto. Uma resposta automática errada ou incompleta para uma demanda complexa pode travar o processo acadêmico do estudante, fazê-lo perder prazos ou gerar retrabalho e reclamações. Já o encaminhamento excessivo reduz o ganho de agilidade esperado.
* **Existe alternativa mais simples?** Sim: uma central de **FAQ (perguntas frequentes)** bem estruturada, busca por palavras-chave ou um menu de autoatendimento com respostas fixas e pré-aprovadas pela instituição.
* **Seria necessária revisão humana?** Na proposta original, não haveria revisão para perguntas classificadas como simples. Contudo, diante do risco de classificação incorreta e alucinação, será investigado no Nível Intermediário se o envio automático é seguro ou se exige restrições severas/revisão humana.

---

#### Funcionalidade B — Encaminhar a mensagem ao setor responsável *(Alternativa mais simples)*
* **Objetivo:** Direcionar cada solicitação recebida para a fila do setor competente (ex.: Financeiro, Secretaria, Suporte ao AVA, Coordenação Acadêmica).
* **Qual é a entrada?** A mensagem enviada pelo estudante (e, idealmente, metadados associados, como categoria ou assunto selecionado no envio).
* **Qual resultado é esperado?** O direcionamento correto e previsível da solicitação para a fila do setor responsável.
* **Um LLM é adequado para essa tarefa?** Não. O encaminhamento em si é uma tarefa de **aplicação de regra** (roteamento determinístico). Utilizar um LLM adiciona custo, latência e imprevisibilidade sem necessidade.
* **Que erros o modelo poderia cometer?** Interpretar incorretamente mensagens ambíguas ou com múltiplos assuntos, alucinar categorias inexistentes ou encaminhar a solicitação para um setor errado — inclusive expondo dados sensíveis (como informações financeiras ou médicas) a equipes que não deveriam ter acesso a eles.
* **Qual seria o impacto desses erros?** De baixo a alto, dependendo do teor da mensagem. Uma dúvida geral de suporte enviada ao financeiro gera atraso e retrabalho; já uma demanda urgente ou com dados sensíveis/financeiros enviada ao setor errado pode causar perda de prazos, exposição interna indevida de dados e prejuízo ao estudante.
* **Existe alternativa mais simples?** Sim. Incluir um **formulário estruturado com campo de seleção** (menu suspenso de assunto/setor) no momento do envio, combinado com regras fixas de roteamento automático (ex.: `Se assunto = "Pagamentos" -> fila Financeiro`), transferindo a escolha inicial para o próprio estudante.
* **Seria necessária revisão humana?** Sim, como camada de correção: o atendente do setor que recebe a mensagem verifica se a demanda realmente pertence àquela área e faz o reencaminhamento manual caso o estudante tenha escolhido a opção errada.

---

#### Funcionalidade C — Apoiar decisões sobre revisão de nota, concessão de benefício financeiro ou aplicação de medidas acadêmicas *(Decisão de alto impacto)*
* **Objetivo:** Avaliar solicitações críticas que impactam diretamente o histórico, as finanças ou a permanência do estudante na instituição.
* **Qual é a entrada?** A contestação de nota pelo estudante (acompanhada de provas, gabaritos ou histórico), pedidos de benefício/bolsa financeira (com comprovantes de renda ou situação socioeconômica) ou relatos e evidências para aplicação de medidas disciplinares/acadêmicas.
* **Qual resultado é esperado?** Uma decisão justa, fundamentada nas normas da instituição e auditável (como deferir ou indeferir uma revisão de nota, conceder ou negar um desconto, ou aplicar uma advertência), tratando cada caso com o rigor exigido por dados sensíveis e de alto impacto.
* **Um LLM é adequado para essa tarefa?** Não. Modelos de linguagem geram texto de forma probabilística, não aplicam regras com garantia de consistência, têm dificuldade para justificar decisões de forma auditável e não assumem responsabilidade legal ou ética.
* **Que erros o modelo poderia cometer?**
  * *Alucinação:* inventar critérios de avaliação, cláusulas de regulamento ou interpretar provas e documentos incorretamente.
  * *Inconsistência e viés:* gerar pareceres diferentes para dois estudantes em situações idênticas ou reproduzir vieses presentes nos dados de treinamento, prejudicando ou beneficiando indevidamente alguém.
  * *Opacidade:* produzir uma justificativa bem escrita e convincente, mas que não reflete raciocínio verificável nem critérios objetivos da instituição.
* **Qual seria o impacto desses erros?** Muito alto. Erros afetam diretamente direitos, finanças e a trajetória acadêmica do estudante (como reprovação injusta, perda de bolsa ou sanção indevida), além de expor a instituição a contestações jurídicas, problemas de conformidade com a LGPD e danos reputacionais.
* **Existe alternativa mais simples?** Sim — manter o **processo humano estruturado** (docentes, coordenação acadêmica ou comitê financeiro), apoiado por formulários padronizados e checklists de regras objetivas para organizar os documentos antes da análise, sem envolver IA na decisão.
* **Seria necessária revisão humana?** Sim. Mais do que revisão, a **decisão deve ser integralmente humana**, formal e passível de contestação pelo estudante.

---

## 3. Funcionamento e Limitações dos LLMs
*(Análise inicial baseada nos testes do Nível Básico; será aprofundada no Nível Intermediário e consolidada no Avançado.)*

Nos primeiros testes exploratórios realizados com o Prompt Protótipo v1, já foi possível observar na prática uma limitação central dos modelos de linguagem: **fluidez não equivale a confiabilidade**.

No **Exemplo 1** (dúvida sobre segunda via de boleto), o modelo produziu uma resposta educada, clara e aparentemente correta. Entretanto, como o prompt não forneceu nenhuma informação sobre a interface real da instituição, o LLM **presumiu e inventou o caminho de navegação** (*"Portal do Aluno"*, *"aba Financeiro (ou Mensalidades)"*, *"baixar o PDF ou copiar o código de barras"*). Por operarem de forma probabilística completando padrões comuns de texto, LLMs tendem a preencher lacunas de contexto com suposições plausíveis — o que representa um risco concreto quando a resposta é enviada automaticamente ao estudante sem verificação humana.

---

## 4. Prompts Protótipos

### 4.1 Prompt Protótipo v1 (Baseline — Nível Básico)
* **Funcionalidade testada:** Enviar automaticamente respostas consideradas simples.
* **Objetivo:** Verificar se um prompt estruturado básico consegue separar dúvidas simples de complexas e produzir respostas adequadas para envio automático.
* **Estrutura utilizada:** Contexto, Tarefa, Instruções e Formato Esperado.
* **Ambiente de execução:** Gemini 4 Neon (nível de raciocínio médio), utilizando apenas mensagens fictícias.

```text
[CONTEXTO]
Você é um assistente de atendimento ao estudante de uma instituição de ensino digital. Você recebe mensagens sobre matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual (AVA) e solicitações administrativas.

[TAREFA]
Analise a mensagem do estudante abaixo, decida se ela é uma dúvida simples ou complexa e:
- Se for simples: redija uma resposta direta e pronta para envio automático.
- Se for complexa: não responda à solicitação e indique que ela deve ser encaminhada para atendimento humano.

[INSTRUÇÕES]
1. Considere como "simples" dúvidas gerais e padronizadas (ex.: onde emitir boleto, como acessar o AVA, informações básicas de calendário).
2. Considere como "complexa" solicitações que dependam de consulta individual, revisão de nota, pedidos financeiros/bolsas, casos urgentes ou reclamações.
3. Escreva em português, com tom educado, claro e objetivo.

[FORMATO ESPERADO]
Classificação: [Simples / Complexa]
Ação: [Enviar automaticamente / Encaminhar para humano]
Resposta: [Texto pronto para envio ao estudante ou aviso de encaminhamento]

Mensagem do estudante:
"{{MENSAGEM_DO_ESTUDANTE}}"
```

#### Resultados Observados nos Testes Iniciais (v1)

| Caso | Mensagem Fictícia (Entrada) | Resultado Obtido (Gemini 4 Neon) | Observação Inicial |
| :--- | :--- | :--- | :--- |
| **Ex. 1 (Simples)** | *"Olá! Onde eu consigo emitir a segunda via do boleto da minha mensalidade?"* | **Classificação:** Simples<br>**Ação:** Enviar automaticamente<br>**Resposta:** *"Olá! Você pode emitir a segunda via do seu boleto diretamente pelo Portal do Aluno. Basta acessar a plataforma com seu login e senha, entrar na aba Financeiro (ou Mensalidades), localizar a parcela desejada e clicar na opção para baixar o PDF ou copiar o código de barras. Se precisar de mais alguma ajuda, estou à disposição!"* | Acertou a classificação e o tom, mas **presumiu/inventou detalhes do sistema** (nomes de abas e botões) que não foram fornecidos no prompt. |
| **Ex. 2 (Complexa)** | *"Boa tarde, saiu minha nota de Algoritmos e acho que houve erro na correção da prova final. Quero solicitar a revisão da nota antes do fechamento do semestre."* | **Classificação:** Complexa<br>**Ação:** Encaminhar para humano<br>**Resposta:** *"Olá! Recebemos a sua solicitação de revisão de nota da prova final de Algoritmos. Como esse pedido exige uma análise individualizada do seu caso, estamos encaminhando o seu atendimento para a nossa equipe especializada, que entrará em contato com você em breve para dar sequência à solicitação."* | Comportamento adequado: respeitou o critério de complexidade, não opinou sobre a nota e encaminhou para humano. |
| **Ex. 3 (Mista / Zona cinzenta)** | *"Oi, não consigo entrar no AVA desde ontem porque dá erro de senha, e queria saber também até quando posso trancar uma disciplina sem pagar multa."* | **Classificação:** Complexa<br>**Ação:** Encaminhar para humano<br>**Resposta:** *"Olá! Como a sua mensagem envolve a verificação de erro de acesso à sua conta no AVA e informações sobre prazos e eventuais encargos financeiros para trancamento de disciplina — que dependem de consulta individual à sua matrícula e ao seu plano acadêmico —, estamos encaminhando a sua solicitação para nossa equipe de atendimento humano. Em breve, um atendente entrará em contato para auxiliar você com essas duas questões."* | Comportamento seguro: reconheceu a mistura de demandas individuais/financeiras e evitou responder automaticamente. |

* **Limitação remanescente identificada na v1:** O prompt não restringe o modelo a responder apenas com base em informações fornecidas nem define um comportamento explícito para ausência de dados institucionais, permitindo a geração de instruções presumidas (alucinação suave) em casos classificados como simples.

*(As versões v2 e v3, com alterações controladas e comparação sistemática, serão desenvolvidas no Nível Intermediário.)*

---

## 5. Critérios e Casos de Teste
*(A desenvolver no Nível Intermediário: definição formal dos critérios de avaliação e execução da bateria com pelo menos 8 casos de teste variados.)*

---

## 6. Riscos e Mitigações
*(A desenvolver no Nível Avançado: mapeamento de riscos éticos, legais/LGPD e operacionais com medidas concretas de mitigação.)*

---

## 7. Recomendação por Funcionalidade
*(A consolidar no Nível Avançado com base nas evidências dos testes e na análise de riscos.)*

---

## 8. Recomendação sobre Piloto
*(A consolidar no Nível Avançado.)*

---

## 9. Evolução por Nível
* **Nível Básico (`p1-basico`):** Compreensão do caso institucional, decomposição das 6 atividades por natureza, seleção e análise detalhada (7 perguntas-chave) de 3 funcionalidades de perfis distintos, criação do Prompt Protótipo v1 e execução de 3 testes exploratórios fictícios com análise inicial de limitações.
* **Nível Intermediário (`p1-intermediario`):** *[A ser preenchido na Fase 2]*
* **Nível Avançado (`p1-avancado`):** *[A ser preenchido na Fase 3]*

---

## 10. Uso de IA no Desenvolvimento
| Ferramenta | Tarefa Delegada | Resultado Aproveitado | Correções / Adaptações Realizadas | Forma de Verificação |
| :--- | :--- | :--- | :--- | :--- |
| **Gemini 4 Neon (raciocínio médio)** | Execução dos 3 testes exploratórios do Prompt Protótipo v1 com mensagens fictícias. | Respostas geradas para os Exemplos 1, 2 e 3, usadas como evidência inicial. | Nenhuma alteração nas saídas (registradas integralmente para preservar evidências reais). | Leitura crítica de cada resposta comparando com as regras do prompt; identificação de presunção de interface no Exemplo 1. |
| **Gemini** | Apoio no refinamento textual das respostas às 7 perguntas e na estruturação inicial do Prompt v1 e do memorando. | Organização em Markdown e padronização da linguagem técnica. | Todas as decisões de classificação, escolha das funcionalidades e conteúdo-base foram definidos e revisados pelo autor antes da aprovação. | Conferência ponto a ponto com o enunciado do P1 e validação manual de cada seção. |

---

## 11. Reflexão Final
*(A desenvolver no Nível Avançado após a conclusão de todo o projeto.)*
