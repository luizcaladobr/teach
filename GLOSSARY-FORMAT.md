# GLOSSARY.md Format (Otimizado — Estilo Luiz Calado)

`GLOSSARY.md` é a **linguagem canônica** deste workspace de ensino. Todas as explicações, exercícios, lições e learning records devem aderir rigorosamente à terminologia definida aqui.

Construir o glossário é parte do processo de aprendizado: comprimir um conceito em uma definição apertada e útil é evidência forte de que o usuário realmente entendeu.

## Estrutura Recomendada

```md
# Glossário: {Tópico da Skill}

{1-2 frases descrevendo o escopo do glossário e sua importância para a missão.}

## Termos Fundamentais

**ROIC (Return on Invested Capital)**:
Lucro operacional líquido de impostos dividido pelo capital total investido (equity + dívida líquida). Mede a eficiência com que a empresa gera retorno sobre todo o capital empregado.
_Avoid (sinônimos ruins ou ambíguos)_: "Retorno sobre o capital", "rentabilidade do capital"
_Related_: WACC, Spread (ROIC - WACC), Economic Value Added (EVA)
_Common Pitfalls_: Usar ROE em empresas de capital intensivo (mascara alavancagem); ignorar ajustes de goodwill e leases.

**WACC (Weighted Average Cost of Capital)**:
Custo médio ponderado do capital da empresa, considerando o custo da dívida após impostos e o custo do equity (CAPM ou build-up). Representa o retorno mínimo exigido pelos investidores.
_Avoid_: "Custo de capital" genérico
_Related_: ROIC, Beta, Risk-free rate, Equity risk premium
_Common Pitfalls_: Usar taxa genérica de 10-12% sem calcular o real; esquecer de ajustar pela estrutura de capital atual.

**Spread (ROIC - WACC)**:
Diferença entre o retorno gerado sobre o capital investido e o custo desse capital. Quando positivo e sustentável, a empresa cria valor econômico.
_Avoid_: "Margem de lucro boa"
_Related_: Value creation, Moat, Competitive advantage
_Common Pitfalls_: Olhar apenas o spread pontual sem tendência histórica e sem considerar reinvestimento necessário.
```

## Regras de Ouro

1. **Adicione um termo só quando o usuário demonstrar domínio real**.  
   O glossário é registro de conhecimento comprimido, não dicionário para o usuário ler e aprender. Se o usuário acabou de ser apresentado ao conceito, espere até ele conseguir usá-lo corretamente antes de promovê-lo aqui.

2. **Seja opinionated e resolva ambiguidades**.  
   Quando existem várias palavras para o mesmo conceito, escolha a melhor e liste as outras como "Avoid". Isso é como a linguagem se comprime e fica precisa.  
   Ex: "Em este workspace, 'set' sempre significa working set — aquecimentos são rastreados separadamente."

3. **Definições apertadas (1-3 frases no máximo)**.  
   Defina **o que o termo É**, não o que ele faz ou como calculá-lo (isso vai para lições ou reference).  
   Use os próprios termos do glossário dentro das definições sempre que possível — isso cria uma rede de significado que facilita o entendimento de conceitos mais complexos depois.

4. **Agrupe por clusters naturais** quando fizer sentido (`## Valuation`, `## Contabilidade`, `## Estratégia`, `## Risco` etc.). Lista plana é aceitável quando os termos são coesos.

5. **Flag ambiguidades explicitamente**.  
   Se o termo é usado de forma solta no mercado, registre a resolução adotada neste workspace.

6. **Revise conforme o entendimento evolui**.  
   Uma definição que o usuário escreveu na semana 1 pode estar errada ou incompleta na semana 6. Atualize no lugar. Não deixe entradas obsoletas.

7. **Adicione valor extra quando relevante**:
   - **Related Terms**: cria rede de conhecimento.
   - **Common Pitfalls & Misconceptions**: previne erros recorrentes (altamente valioso).
   - **Etymology / Origem** (opcional): ajuda a fixar o conceito (ex: "Economic Moat" popularizado por Warren Buffett).
   - **Exemplo de Uso Rápido** (1 frase): reforça aplicação.

## Exemplo de Entrada Avançada

```md
**Economic Moat**:
Vantagem competitiva sustentável que permite à empresa manter retornos acima da média por longos períodos, protegendo-a de concorrentes (análogo a um fosso medieval).
_Avoid_: "Vantagem competitiva" genérica, "diferencial"
_Related_: ROIC sustentável, Switching costs, Network effects, Cost advantage, Intangible assets (brand, patents)
_Common Pitfalls_: Confundir moat temporário (ex: inovação única) com moat duradouro; superestimar moat de empresas em setores disruptivos.
_Origem popularizada por_: Warren Buffett / Pat Dorsey (Morningstar).
_Exemplo rápido_: A capacidade da Apple de manter margens altas mesmo com concorrência agressiva de Android é classicamente atribuída ao seu moat de ecossistema e brand.
```

## Dica Final (Luiz Calado style)

Um glossário excelente não é o mais completo — é o mais **útil e preciso** para tomada de decisão rápida no contexto da missão do usuário.

Quando o usuário conseguir consultar o glossário em 5 segundos e tomar uma decisão melhor, você acertou.