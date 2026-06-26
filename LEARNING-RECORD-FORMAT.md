# Learning Record Format (Otimizado — Estilo Luiz Calado)

Learning records vivem em `./learning-records/` e usam numeração sequencial: `0001-slug-descritivo.md`, `0002-...`, etc.

Eles são o equivalente em ensino dos **Architecture Decision Records (ADRs)**: capturam lições não-óbvias, insights chave, conhecimento prévio declarado, correções de misconceptions e — mais importante — **evidência de aplicação real** que vai guiar sessões futuras.

São usados para calcular a **Zone of Proximal Development (ZPD)** com precisão.

## Template Mínimo (Suficiente na maioria dos casos)

```md
# {Título curto e descritivo do que foi aprendido ou estabelecido}

{1-4 frases: o que foi aprendido ou estabelecido + por que isso importa para as próximas sessões + evidência concreta de aplicação ou entendimento.}
```

Exemplo:
```md
# ROIC > ROE como métrica principal para empresas de capital intensivo

Entendi que para empresas como Vale, Petrobras e outras de capital intensivo, o ROIC (Return on Invested Capital) é mais revelador que o ROE porque considera o custo real do capital empregado. Isso muda meu filtro de screener: agora priorizo empresas com ROIC consistente > 15% e spread positivo vs WACC. Evidência: recalculei os últimos 5 anos da VALE3 usando dados do próprio site de RI e confirmei o padrão.
```

## Seções Opcionais (Use apenas quando adicionam valor real)

```md
# Título

**Status**: active | superseded by LR-00XX

**O que foi estabelecido**
{...}

**Evidência**
- {Como o usuário demonstrou o entendimento (exercício completado, decisão real tomada, pergunta avançada feita, paper trading executado, etc.)}
- {Fontes consultadas para validar}

**Implicações para futuras sessões**
- {O que isso habilita agora?}
- {O que isso torna desnecessário ou arriscado?}
- {Próximo passo lógico no ZPD}

**Nível de Maestria** (opcional)
- Atual: {Novice | Intermediate | Advanced | Expert}
- Confiança auto-avaliada (1-10): { }
- Evidência de aplicação real: {Sim/Não + descrição curta}

**Aplicação no Mundo Real**
{Descreva qualquer aplicação prática já feita ou planejada para os próximos 7-14 dias. Isso é o que transforma conhecimento em sabedoria.}

**Notas**
{Qualquer observação adicional relevante}
```

## Regras de Quando Escrever um Learning Record

Escreva **sempre que** qualquer uma destas for verdadeira:

1. **Entendimento genuíno demonstrado com evidência** — não só "entendi", mas o usuário usou o conceito corretamente em contexto novo ou tomou uma decisão baseada nele.
2. **Conhecimento prévio declarado** — "Já sei X em nível Y". Registre a profundidade alegada + evidência para não reensinar.
3. **Misconception corrigido** — O usuário acreditava em algo errado e agora entende o porquê. Estes são extremamente valiosos porque preveem tropeços futuros.
4. **Missão evoluiu** — O usuário descobriu que na verdade se importa com algo diferente. Sempre cross-link para `MISSION.md` e atualize-o.
5. **Aplicação real no mundo** — O usuário usou a skill fora do ambiente de ensino (ex: tomou decisão de investimento, deu feedback em reunião, executou exercício físico com técnica nova). Isso é ouro para sabedoria.

## O que NÃO qualifica como Learning Record

- Material meramente coberto em lição (cobertura ≠ aprendizado).
- Definições que já estão no `GLOSSARY.md`.
- Logs de sessão ("Hoje fizemos X"). Learning records são **decision-grade insights**, não diário.
- Auto-relatos vagos sem evidência ("Acho que entendi").

## Supersession (Importante para evolução do entendimento)

Quando um registro posterior contradiz ou aprofunda um anterior (entendimento evoluiu ou foi corrigido), marque o antigo como:

```yaml
Status: superseded by LR-0042
```

**Nunca delete** registros antigos. A história de como o entendimento evoluiu é sinal valioso para o agente e para o usuário.

## Dica de Ouro (Luiz Calado style)

O melhor learning record é aquele que responde:
> "Depois de registrar isso, qual é a próxima lição ou decisão que o usuário está pronto para tomar que ele **não estava** pronto antes?"

Se você não conseguir responder isso claramente, o registro provavelmente não é necessário ainda.

Mantenha-os curtos, específicos e ligados à **aplicação real**. Conhecimento sem aplicação é entretenimento. Com aplicação documentada, vira sabedoria e vantagem competitiva.