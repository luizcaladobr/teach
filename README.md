# Skill Teach Otimizado — Estilo Luiz Calado

**Framework avançado para ensino estruturado de skills via Agentes de IA (Grok / Agent Skills)**

Inspirado no excelente trabalho original de [andreluisrabelo/skill-teach](https://github.com/andreluisrabelo/skill-teach) (baseado na metodologia de Matt Pocock), esta versão foi **otimizada no estilo de Luiz Calado**:

- **Prático e estratégico**: Foco implacável em resultados reais, ROI do aprendizado e aplicação no mundo profissional/financeiro.
- **Orientado a outcomes**: Missões claras com métricas de sucesso mensuráveis.
- **Alta confiança e sabedoria**: Ênfase em fontes primárias, comunidades de alto sinal e sabedoria prática (não só conhecimento).
- **Profissional e escalável**: Templates robustos, versionamento, checklists de qualidade, integração com fluxos de trabalho modernos de Agent Skills.
- **Copiloto de IA poderoso**: O agente ensina de forma personalizada, mas sempre direciona para aplicação real e comunidades humanas.

## Principais Otimizações

1. **SKILL.md aprimorado**:
   - Frontmatter expandido com version, tags, categories, observability hints.
   - Seções novas: Mastery Tracking, Lesson Quality Rubric, Tool Integration, Progressive Disclosure, Self-Improvement do framework.
   - Filosofia mais acionável: deliberate practice, spaced repetition implícito via learning records, feedback loops apertados.
   - Exemplos contextualizados em finanças, carreira e IA aplicada.

2. **MISSION-FORMAT.md otimizado**:
   - Adicionados: KPIs/Success Metrics, Timeline & Milestones, Resources & Constraints detalhados, Risks & Mitigations, "Why Now?" e "Custo de não aprender".
   - Mais estratégico: alinha com planejamento financeiro e de carreira.

3. **LEARNING-RECORD-FORMAT.md**:
   - Campos opcionais expandidos: Mastery Level, Confidence Score, Next Milestone, Real-World Application Evidence.
   - Foco em evolução de entendimento e impacto prático.

4. **GLOSSARY-FORMAT.md**:
   - Adicionados: Related Terms, Common Pitfalls & Misconceptions, Etymology/Origin (quando relevante), Usage Examples.
   - Ainda mais opinionated e útil como referência rápida.

5. **RESOURCES-FORMAT.md**:
   - Categorias expandidas: Knowledge (Primary/Secondary), Tools & Software, Courses & Programs, Communities & Networks (Online/Offline/Professional), Newsletters & Podcasts.
   - Rubrica de avaliação de fontes.
   - Seção explícita de Gaps + plano para preenchê-los.
   - Foco em fontes de alto sinal para profissionais (ex: relatórios de bancos centrais, papers acadêmicos, masterminds pagos).

6. **Novos artefatos recomendados** (opcionais mas poderosos):
   - `PROGRESS.md`: Visão consolidada do nível de maestria na skill.
   - `QUALITY-CHECKLIST.md`: Rubrica para avaliar qualidade de lições criadas.
   - `REFERENCE/` e `LESSONS/` mantidos com foco em HTML bonitos, prontos para impressão/revisão.

## Como Usar

1. Clone ou copie esta estrutura para um diretório de workspace de ensino (ex: `~/teaching-workspaces/investir-em-acoes`).
2. Inicie o agente Grok com a skill `teach` (ou a versão otimizada que você deployar).
3. O agente criará/populará automaticamente:
   - `MISSION.md`
   - `RESOURCES.md`
   - `learning-records/`
   - `lessons/*.html` (lições bonitas)
   - `reference/*.html` (cheat sheets)
   - `GLOSSARY.md`
   - `NOTES.md`
   - Opcionalmente `PROGRESS.md`

**Comando sugerido para abrir lição**:
```bash
open lessons/0001-nome-da-licao.html   # macOS
xdg-open lessons/0001-nome-da-licao.html  # Linux
start lessons/0001-nome-da-licao.html  # Windows
```

## Filosofia Central (Estilo Luiz Calado)

> "Conhecimento sem aplicação é apenas potencial. Sabedoria é conhecimento aplicado com disciplina no mundo real, gerando resultados mensuráveis e liberdade financeira/profissional."

O agente deve:
- Nunca confiar apenas no conhecimento paramétrico — sempre ancorar em fontes de alta confiança.
- Ensinar **uma coisa de cada vez**, com win tangível imediato.
- Medir progresso via evidência real (exercícios completados, decisões tomadas no mundo real, feedback de pares/mentores).
- Empurrar o usuário para **comunidades e mentoria humana** para desenvolver sabedoria.
- Usar a IA como **copiloto de alto desempenho**: curadoria, personalização, feedback rápido — mas o voo é do piloto (usuário).

## Contribuições e Versionamento

- Versão original: andreluisrabelo (inspirado em Matt Pocock)
- Versão otimizada: Grok (xAI) no estilo Luiz Calado — Junho 2026
- Recomendação: Versione seu próprio `SKILL.md` e os artefatos do workspace. Use tags semânticas.

Este framework transforma o ensino de skills em um processo profissional, mensurável e de alto impacto — exatamente como Luiz Calado aborda educação financeira e uso estratégico de IA.

---

**Próximos passos recomendados**:
- Deploy esta skill otimizada no seu ambiente Grok (copie o SKILL.md otimizado para sua pasta de skills).
- Teste com uma missão real (ex: "Dominar análise fundamentalista para minha carteira de investimentos").
- Itere o framework com base no que funciona para você.

Se quiser variações (ex: versão focada 100% em finanças pessoais ou em skills de liderança), é só pedir!