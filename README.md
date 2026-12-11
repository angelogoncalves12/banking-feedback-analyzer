<div align="center">

  <h1>🏦 Análise de Feedbacks Bancários com IA</h1>
  <p><strong>Framework de Engenharia de Prompts para transformar avaliações de clientes financeiros em planos acionáveis de Produto e Experiência do Cliente (CX).</strong></p>

  <!-- Badges -->
  <p>
    <img src="https://img.shields.io/badge/Status-Concluído-1D4ED8?style=for-the-badge" alt="Status"/>
    <img src="https://img.shields.io/badge/Focus-Prompt%20Engineering-0369A1?style=for-the-badge" alt="Prompt Engineering"/>
    <img src="https://img.shields.io/badge/Domain-Fintech%20%26%20CX-1E3A8A?style=for-the-badge" alt="Fintech & CX"/>
    <img src="https://img.shields.io/badge/Code-Open%20Source-0284C7?style=for-the-badge" alt="Código Aberto"/>
  </p>

</div>

---

## 📌 Sobre o Projeto

Este projeto estrutura um **modelo de prompt de alta precisão** voltado para serviços financeiros, permitindo que equipes de **Experiência do Cliente (CX)**, **Produtos Digitais** e **Atendimento** processem grandes volumes de comentários sobre aplicativo bancário, transferências via **Pix**, **cartões** e **suporte digital**.

O objetivo é eliminar análises subjetivas e extrair rapidamente pontos de atrito, padrões recorrentes, elogios e prioridades de resolução com guardrails rígidos contra alucinações e vazamento de dados sensíveis.

---

## 🎯 Escopo da Análise & Campos Suportados

O prompt foi projetado para receber bases tabulares ou textuais (CSV, JSON ou listas) contendo:
- **Metadados do Registro:** Data do feedback e canal de origem (App Store, Play Store, Reclame Aqui, Chat, Pesquisa NPS).
- **Conteúdo & Produto:** Texto do comentário, produto/serviço citado (App, Pix, Cartão, Suporte) e categoria do atendimento.
- **Métrica:** Nota de satisfação atribuída pelo cliente.

### O que a IA entrega na saída:
1. **Resumo Executivo:** Visão panorâmica do cenário em até 5 linhas.
2. **Matriz de Diagnóstico (Tabela):** Agrupamento por tema, sentimento predominante, evidência anonimizada, impacto percebido e ação prática recomendada.
3. **Top 3 Prioridades:** Ranking justificado do que deve ser atacado primeiro pelos times de produto e suporte.

---

## 🚀 Como Usar

1. **Prepare e anonimize sua base:** Remova nomes completos, CPFs, números de conta, telefones ou qualquer dado bancário sensível antes de enviar à IA.
2. **Copie o prompt abaixo:** Cole na sua ferramenta de IA generativa (ChatGPT, Gemini, Claude ou Copilot).
3. **Anexe ou cole os feedbacks:** Envie os registros logo abaixo do prompt para gerar o relatório estruturado.

### 📋 Prompt Estruturado (Pronto para Copiar)

```text
Atue como analista de experiência do cliente especializado em serviços financeiros.

Sua tarefa é analisar feedbacks de clientes sobre o aplicativo bancário, transferências via Pix, cartões e suporte digital para identificar os principais pontos de atrito, elogios, temas recorrentes e oportunidades de melhoria.

Contexto: A análise será utilizada pelas áreas de Experiência do Cliente, Produtos Digitais e Atendimento para priorizar melhorias que reduzam reclamações e aprimorem a jornada dos clientes nos canais digitais.

Dados disponíveis: Serão fornecidos registros com data do feedback, canal de origem, texto do comentário, produto ou serviço mencionado, nota de satisfação e, quando disponível, categoria do atendimento.

Instruções de análise:
1. Classifique cada feedback por tema, sentimento (positivo, negativo ou neutro), nível de urgência e produto citado.
2. Identifique padrões recorrentes, problemas mais relevantes, elogios e oportunidades de melhoria.
3. Baseie todas as conclusões em evidências presentes nos comentários, utilizando exemplos curtos e anonimizados quando necessário.
4. Sugira ações práticas para as equipes responsáveis por produto, atendimento e experiência do cliente.
5. Destaque possíveis limitações da base, como poucos comentários sobre determinado produto ou ausência de informações relevantes.

Formato da resposta:
- Um resumo executivo de até cinco linhas.
- Uma tabela com: tema, sentimento predominante, evidência observada, impacto percebido e ação sugerida.
- Uma lista com as três prioridades recomendadas, justificadas pelos feedbacks analisados.

Restrições:
- Use exclusivamente os dados fornecidos.
- Não invente números, causas, perfis de clientes ou conclusões.
- Não exponha nomes, contatos, dados bancários ou qualquer outra informação pessoal/sensível.
- Não ignore comentários negativos, mesmo que sejam minoritários.
- Informe claramente quando não houver evidências suficientes para uma conclusão.
- Use linguagem simples, objetiva e voltada à tomada de decisão.
```

🔒 Governança, Privacidade & Boas Práticas (LGPD)

    Anonimização Prévia: Nunca submeta bases brutas contendo dados pessoais identificáveis (PII) ou credenciais bancárias em ferramentas externas de IA.

    Controle de Alucinação (Grounding): O prompt impõe restrições explícitas para que o modelo utilize exclusivamente os registros fornecidos, sinalizando lacunas de dados em vez de inferir causas não comprovadas.

    Visibilidade de Riscos: Comentários negativos minoritários são preservados na análise para evitar que falhas críticas de segurança ou indisponibilidade no Pix/App sejam mascaradas pelo volume médio.

👨‍💻 Autor

Desenvolvido por Angelo Gonçalves (@clangsdev).

    🐙 GitHub: @angelogoncalves12

    💼 LinkedIn: Angelo Gonçalves

    📸 Instagram: @clangsdev
