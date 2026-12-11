# Meu Kit de IA para Ciência de Dados
### Desafio de Projeto - DIO

<a href="https://www.linkedin.com/in/vin%C3%ADcius-de-oliveira-silva-645097194/"><img src="https://static.licdn.com/aero-v1/sc/h/akt4ae504epesldzj74dzred8" alt="LinkedIn Icon" width="14px" height="14px"> LinkedIn</a>

---

## 📌 Sobre o Projeto

Este projeto foi desenvolvido como Desafio de Projeto da [DIO](https://www.dio.me/). O objetivo é montar um kit de IA para o dia a dia e delegar uma tarefa real, mantendo a decisão final comigo.

Minha formação é em **Ciência de Dados**, e adaptei o kit para apoiar a **análise exploratória de dados** e a comunicação dos resultados.

O kit original foi criado pelo Expert Bruno Lima, com os prompts, templates, checklists e skills usados nas Aulas.

**Copie → adapte → teste → confira → melhore**

## 🧰 Templates do Repositório

| Template | Para que serve | Aplicação no meu contexto |
|---|---|---|
| [Bom pedido](02-templates/01-bom-prompt.md) | Contexto, instrução, objetivo e formato | Base para pedir código e análises com contexto suficiente |
| [Pesquisa e decisão](02-templates/02-pesquisa-e-decisao.md) | Pergunta, pesquisa, critérios, comparação e decisão | Comparar métodos, métricas e bibliotecas com base em fontes |
| [Delegação](02-templates/03-delegacao.md) | Objetivo, contexto, recursos, limites e sucesso | Entregar à IA uma análise exploratória |

## 🗂️ Outros Materiais de Apoio

| Material | Uso |
|---|---|
| [Adaptar a comunicação](01-prompts/02-adaptar-comunicacao.md) | Base do meu segundo atalho |
| [Comparar alternativas](01-prompts/04-comparar-alternativas.md) | Apoio para escolher métodos e modelos |
| [Antes de delegar](03-checklists/03-antes-de-delegar.md) | Revisar o pedido antes de enviar |
| [Pare, Confira, Use](03-checklists/01-pare-confira-use.md) | Conferir números, conclusões e fontes |
| [Revisar texto da IA](03-checklists/02-revisar-texto-da-ia.md) | Verificar se a IA inventou algo |
| [Supervisão e checkpoints](05-delegacao-e-automacao/02-supervisao-e-checkpoints.md) | Acompanhar plano, execução e resultado |
| [Como estruturar uma skill](04-skills/01-como-estruturar-uma-skill.md) | Próximo passo: transformar o atalho de análise em skill |

---

## 🚀 Minha Entrega

### 🎯 Minha Tarefa Real

Escolhi **fazer a análise exploratória de uma base de dados**. É a etapa que se repete no começo de cada projeto de dados: entender as colunas, verificar a qualidade, encontrar padrões e resumir o que foi visto. A IA acelera o código, e a interpretação continua sendo minha.

### ⚡ Meus Atalhos

#### Atalho 1: planejar a análise exploratória

Adaptado do [template de bom pedido](02-templates/01-bom-prompt.md).

**Fica fixo:** as etapas e as regras. **Muda a cada uso:** a base, a pergunta e o dicionário de dados.

```text
CONTEXTO
Sou formado em Ciência de Dados e vou analisar a base [nome], que trata de
[assunto]. Colunas e tipos: [dicionário de dados].

INSTRUÇÃO
Escreva um código em Python (pandas e matplotlib) para a análise exploratória:
tipos, valores ausentes, duplicados, outliers, distribuições e correlações.

OBJETIVO
Responder [pergunta] e decidir os próximos passos.

FORMATO
Código comentado, em blocos, com a explicação do que conferir em cada saída.

REGRAS
- Não invente colunas nem resultados.
- Não remova nem preencha dados sem explicar e pedir minha aprovação.
- Não trate correlação como causa.
```

#### Atalho 2: explicar resultados para quem não é da área

Adaptado de [Adaptar a comunicação](01-prompts/02-adaptar-comunicacao.md).

**Fica fixo:** o tom, o formato e as regras. **Muda a cada uso:** o público, a decisão e os resultados.

```text
Preciso comunicar os resultados abaixo para [público], que precisa decidir
[decisão].

Use linguagem simples e entregue:
1. as três principais descobertas;
2. o que cada uma significa na prática;
3. as limitações dos dados;
4. os próximos passos sugeridos.

Separe fatos encontrados de sugestões suas. Não invente números nem trate
correlação como causa.

Resultados:
[cole aqui, sem dados pessoais ou confidenciais]
```

### 🤝 Minha Delegação

Criada a partir do [template de delegação](02-templates/03-delegacao.md).

```text
OBJETIVO
Fazer a análise exploratória da base anexada e responder: [pergunta].

CONTEXTO
Sou formado em Ciência de Dados. A base é pública e trata de [assunto].

RECURSOS
O arquivo [nome.csv], o dicionário de dados e Python.

LIMITES
- Não alterar o arquivo original.
- Não remover nem preencher dados sem minha aprovação.
- Não inventar informações nem concluir causalidade.
- Não publicar nem compartilhar nada.

SUCESSO
Código que roda do início ao fim, resumo da qualidade dos dados, três a cinco
descobertas sustentadas por números ou gráficos e limitações apontadas.

Antes de começar, mostre como pretende realizar essa tarefa.
```

---

## 📚 Aprendizados

Os princípios das Aulas que orientam este kit:

- **Bom pedido:** quanto menos a IA precisa adivinhar, melhor consigo avaliar a resposta.
- **Delegação:** objetivo, contexto, recursos, limites e sucesso.
- **Supervisão:** definir → delegar → acompanhar → validar.
- **Segurança:** pare → confira → use. Provável não é o mesmo que verdadeiro.

## 📂 Estrutura do Repositório

```text
📁 meu-kit-de-ia/
│
├── README.md
├── 📁 01-prompts/
├── 📁 02-templates/
├── 📁 03-checklists/
├── 📁 04-skills/
└── 📁 05-delegacao-e-automacao/
```

---

**Desafio de Projeto | DIO**

*Projeto desenvolvido para fins educacionais.*
