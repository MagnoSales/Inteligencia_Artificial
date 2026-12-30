# Engenharia de prompt para LLMs: do simples ao avançado

Guia em português com técnicas de prompt para modelos de linguagem (LLMs) usados em inteligência artificial generativa: Zero-shot, One-shot, Few-shot, Least-to-Most, Chain-of-Thought, Chain-of-Verification e Self-consistency, com exemplos, prós e contras e um quadro comparativo.

<img width="941" height="527" alt="Ilustração do guia de prompts para LLMs" src="https://github.com/user-attachments/assets/d3fdcc20-5b62-4de9-b6bf-7da9d60b1dff" />

Também disponível em [PDF](Do%20Simples%20ao%20Avan%C3%A7ado%20%E2%80%94%20Guia%20Comparativo%20para%20Maximizar%20Resultados%20em%20LLMs.pdf) e [Word](Do%20Simples%20ao%20Avan%C3%A7ado%20%E2%80%94%20Guia%20Comparativo%20para%20Maximizar%20Resultados%20em%20LLMs.docx).

## Sumário

1. [A importância dos prompts](#a-importância-dos-prompts)
2. [Modelos de prompting](#modelos-de-prompting)
3. [Quadro comparativo](#quadro-comparativo)
4. [Recomendações práticas](#recomendações-práticas)
5. [Conclusão](#conclusão)

## A importância dos prompts

Os **prompts** são o elo entre o raciocínio humano e o potencial dos modelos de linguagem (LLMs). Um bom prompt transforma uma instrução genérica em um direcionamento preciso e eficiente, otimizando tempo, custo e qualidade das respostas. Entender os **diferentes modelos de prompting** é fundamental para dominar a interação com sistemas baseados em IA generativa e garantir resultados previsíveis e de alto valor.

## Modelos de prompting

### Zero-shot Prompting

Sem exemplos: o modelo interpreta a instrução diretamente. Use para tarefas simples, diretas e de linguagem comum. **Dica:** especifique o formato e o tom desejados.

**Exemplo:**

```text
Resuma o conceito de sustentabilidade em uma frase.
```

- **Prós:** simples, rápido, barato.
- **Contras:** pode gerar respostas genéricas ou imprecisas.

### One-shot Prompting

Inclui **um único exemplo** que guia o formato da resposta. Ideal para perguntas estruturadas.

**Exemplo:**

```text
Exemplo:
Pergunta: O que é IA?
Resposta: É a capacidade de máquinas executarem tarefas que exigem inteligência humana.

Agora: O que é aprendizado de máquina?
```

- **Prós:** aumenta a consistência.
- **Contras:** depende da qualidade do único exemplo.

### Few-shot Prompting

Fornece **vários exemplos** para o modelo aprender o padrão desejado.

**Exemplo:**

```text
Traduza:
1. Bom dia → Good morning
2. Boa noite → Good night
3. Como vai você? →
```

- **Prós:** melhor coerência e formato.
- **Contras:** consome mais tokens.

### Least-to-Most Prompting

Divide a tarefa em subtarefas simples, construindo o raciocínio passo a passo. Excelente para planejamento e explicações analíticas.

**Exemplo:**

```text
1. Liste os problemas ambientais.
2. Explique cada um em uma frase.
3. Sugira soluções.
```

- **Prós:** melhora a lógica e a clareza.
- **Contras:** respostas longas e mais lentas.

### Chain-of-Thought Prompting

Estimula o raciocínio explícito: o modelo explica o processo antes da resposta final.

**Exemplo:**

```text
Resolva: Uma loja vende um produto por R$ 80 e dá 15% de desconto. Um cliente compra
3 unidades e paga um único frete de R$ 12. Quanto ele paga no total?
Pense passo a passo antes de responder.
```

- **Prós:** aumenta a precisão lógica.
- **Contras:** pode gerar textos excessivamente longos.

### Chain-of-Verification

Adiciona uma camada de checagem: o modelo **gera e revisa** a própria resposta.

**Exemplo:**

```text
Diga o nome da capital do Canadá e depois verifique se está correta.
```

- **Prós:** reduz erros factuais.
- **Contras:** maior custo e tempo de resposta.

### Self-consistency Prompting

O modelo gera **vários raciocínios** para a mesma pergunta e fica com a resposta mais frequente. Ideal para problemas de lógica e cálculo com resposta definida. Na técnica original, o mesmo prompt é executado várias vezes; pedir várias resoluções em um único prompt é uma aproximação.

**Exemplo:**

```text
Resolva de três maneiras diferentes e informe a resposta que mais se repetir:
Um trem percorre 120 km em 1h30. Mantendo a velocidade, quantos quilômetros
percorre em 4 horas?
```

- **Prós:** resultados mais confiáveis.
- **Contras:** alto custo computacional.

## Quadro comparativo

| Modelo | Complexidade | Exige exemplos | Custo | Confiabilidade | Melhor uso |
|---|---|---|---|---|---|
| Zero-shot | Muito baixa | Não | Baixo | Média | Tarefas diretas |
| One-shot | Baixa | 1 exemplo | Baixo | Boa | Formatos repetitivos |
| Few-shot | Média | Vários | Médio | Alta | Tradução, resumo |
| Least-to-Most | Média-alta | Opcional | Médio | Alta | Planejamento |
| Chain-of-Thought | Alta | Não | Médio-alto | Alta | Lógica e cálculo |
| Chain-of-Verification | Alta | Não | Alto | Muito alta | Revisão e precisão |
| Self-consistency | Muito alta | Não | Muito alto | Muito alta | Lógica e cálculo complexos |

## Recomendações práticas

- **Combine técnicas:** Few-shot + Chain-of-Verification é uma dupla poderosa.
- **Defina contexto e formato** sempre que possível.
- **Revise saídas longas**, pois CoT (Chain-of-Thought) e CoVe (Chain-of-Verification) podem ser verbosos.
- **Economize tokens** usando Zero-shot ou One-shot quando a tarefa for simples.
- **Ajuste a temperatura, se o modelo permitir** (ex.: 0.3 para precisão, 0.7 para criatividade). Alguns modelos atuais não permitem o ajuste ou o tratam de outra forma.

## Conclusão

A evolução dos modelos de prompting reflete o amadurecimento da interação entre humanos e LLMs. Dominar cada técnica permite criar prompts mais inteligentes, previsíveis e estratégicos: um diferencial competitivo em comunicação, negócios e tecnologia.

## Licença

Este guia está sob a licença [CC BY 4.0](LICENSE): você pode usar e adaptar, desde que dê os créditos ao autor.

