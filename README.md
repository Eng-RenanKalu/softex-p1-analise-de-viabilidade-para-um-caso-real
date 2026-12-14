# P1 — Análise de Viabilidade para um Caso Real

## Resumo do Caso
Uma instituição de ensino digital recebe milhares de mensagens mensais de estudantes sobre matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual e solicitações administrativas. Atualmente, a triagem, o encaminhamento e as respostas iniciais são feitos manualmente pela equipe de atendimento.

Para reduzir o tempo de atendimento, a instituição avalia utilizar Inteligência Artificial (LLMs) em atividades como classificação de assuntos, priorização, encaminhamento, geração de rascunhos, envio automático de respostas simples e apoio a decisões acadêmicas e financeiras.

## Objetivo do Projeto
Responder à pergunta motriz: **"Esse problema deveria realmente ser resolvido com inteligência artificial?"**

O objetivo é produzir uma recomendação técnica fundamentada sobre onde, como e sob quais condições a IA deve — ou não deve — ser utilizada, com base em análise de funcionalidades, testes com prompts protótipos, avaliação de riscos e comparação com alternativas mais simples.

## Ferramentas Utilizadas
* **Modelo de IA:** Gemini Neon (nível de raciocínio médio) — utilizado para execução dos prompts protótipos e validação dos casos de teste fictícios.
* **Versionamento e Documentação:** GitHub (repositório público com controle de evolução por tags/releases) e Markdown.

## Instruções para Reproduzir os Testes
1. Acesse os prompts protótipos documentados na seção **Prompts Protótipos** do [`MEMORANDO_TECNICO.md`](./MEMORANDO_TECNICO.md).
2. Abra uma nova sessão no **Gemini Neon (nível de raciocínio médio)** para evitar interferência de histórico entre execuções.
3. Substitua o marcador `{{MENSAGEM_DO_ESTUDANTE}}` pelas mensagens fictícias descritas nas tabelas de teste do memorando e compare a saída obtida com os critérios definidos.

## Estrutura dos Arquivos e Entregas
* `README.md` — Contexto geral do repositório, ferramentas e instruções de reprodução.
* [`MEMORANDO_TECNICO.md`](./MEMORANDO_TECNICO.md) — Documento principal com a análise das funcionalidades, prompts, testes, riscos e recomendação técnica.
* **Vídeo de Apresentação:** *[Link do YouTube (não listado) a ser inserido na etapa final]*

## Autor
* **Nome:** [Seu Nome Completo]
