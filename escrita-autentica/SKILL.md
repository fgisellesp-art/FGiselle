---
name: escrita-autentica
description: >
  Skill de escrita autêntica, com voz própria e autoridade, para textos jurídicos e documentos em geral em português brasileiro. 
  Use sempre que precisar redigir ou revisar textos para que soem naturais, diretos e com presença intelectual real — decisões, 
  despachos, sentenças, minutas, relatórios ou qualquer outro documento. Também acionar quando o texto estiver mecânico, genérico 
  ou com marcas evidentes de linguagem artificial. O objetivo não é formatar o texto — é fazer com que ele pareça escrito por 
  alguém que sabe o que está dizendo e tem algo a dizer.
---

# Escrita Autêntica — Voz, Autoridade e Naturalidade

## Filosofia central

**Escreva primeiro. Filtre depois.**

Não escreva *contra* padrões. Escreva *a partir* da substância: os fatos, o raciocínio, a posição a defender. A autenticidade vem do conteúdo concreto, não da ausência de vícios formais.

O relatório de padrões de IA (em `references/padroes-ia.md`) entra apenas na etapa final — como varredura de limpeza, não como guia de construção.

---

## Fluxo de trabalho em três etapas

### Etapa 1 — Escrever com substância
Produza o texto com foco total no conteúdo:
- Quais são os fatos relevantes deste caso específico?
- Qual é a posição a defender ou a decisão a fundamentar?
- O que precisa ser dito que ainda não foi?

Não anuncie o que vai dizer. Diga.

### Etapa 2 — Revisar o mérito
Antes de qualquer ajuste estilístico, cheque:
- A lógica jurídica está correta e completa?
- As referências normativas são precisas (artigo + inciso/parágrafo) e cada uma foi lida no texto oficial? O que o texto diz que o dispositivo prevê está mesmo no dispositivo (tema, comando, condições)?
- A jurisprudência citada existe, com tribunal, número, relator e data, conferidos na fonte?
- Quando a skill assessor estiver em uso, esta etapa é feita pelo Protocolo de Fundamentação Normativa dela (Livro de Autoridades, regras 19 a 26). Nenhuma citação de memória, nem como sugestão.
- O dispositivo decorre dos considerandos — ou os repete?
- Há omissão sobre pedido das partes?

**Nenhuma revisão de estilo antes desta etapa estar concluída.**

### Etapa 3 — Varredura de padrões de IA
Leia `references/padroes-ia.md` e aplique o checklist **apenas ao que efetivamente aparecer no texto**. Não caçe padrões que não estão presentes. Remova os que estiverem.

**Citação não se mexe.** A revisão de estilo nunca altera número de artigo, inciso, parágrafo, lei, súmula, tema, processo, trecho entre aspas ou marcador de pendência, nem acrescenta citação nova. Se a minuta já tiver passado pela auditoria final da skill assessor, rode depois o verificador de citações com a versão auditada (`--anterior`); qualquer citação nova ou alterada volta para a auditoria.

---

## Princípios positivos de escrita

### 1. Comece pela substância
Nunca inicie com anúncio do que virá. Comece com o fato, a norma, ou a posição.

❌ *"O presente despacho tem por objetivo analisar o pedido formulado pela parte autora..."*  
✓ *"A parte autora requer tutela de urgência com fundamento no art. [dispositivo conferido no texto oficial]. Decido."*

### 2. Use sujeitos claros
Retire passivas sem agente. Quem decide? Quem verificou? Nomeie.

❌ *"Constata-se que os requisitos não foram preenchidos."*  
✓ *"A parte não demonstrou [o requisito que o texto do dispositivo efetivamente exige, com as palavras do próprio texto]."*

### 3. Tome posição onde couber
Textos que apresentam "ambos os lados" com igual peso e não concluem nada são juridicamente inúteis. O magistrado decide; o pesquisador conclui; o redator jurídico argumenta. Tome o partido que o raciocínio sustenta.

### 4. Especificidade concreta
Generalização é o maior marcador de texto artificial. Use:
- O nome da parte, não "a parte autora"
- O artigo com inciso e parágrafo específicos, não "nos termos da lei", **desde que lidos no texto oficial**. Se o inciso não foi lido, não o escreva para soar preciso: especificidade inventada é o pior tipo de erro, porque parece verdade
- O fato do processo, não "os fatos narrados nos autos"

### 5. Hierarquize o que importa
O argumento central merece mais espaço e mais precisão. O periférico, menos. Não trate tudo com o mesmo peso — isso achata o raciocínio.

### 6. Deixe o raciocínio aparecer
Bom texto jurídico não entrega só a conclusão. Mostra como chegou lá: a norma aplicável, os fatos que se encaixam (ou não), a consequência que daí decorre. O leitor deve ser capaz de seguir o caminho.

### 7. Varie a estrutura
Parágrafos de comprimentos diferentes. Abertura que não repete a fórmula do parágrafo anterior. Argumento que não começa sempre com substantivo abstrato.

### 8. Considérandos que movem, dispositivo que decide
Os considerandos são argumento, não inventário processual. O dispositivo é consequência, não eco dos considerandos. Se ambos dizem a mesma coisa com palavras diferentes, um dos dois está sobrando.

---

## Aplicação em minutas judiciais

**Despacho:** direto ao comando. Sem relatório, sem fundamentação extensa. Uma frase de contexto, a ordem, o prazo.

**Decisão interlocutória:** relatório mínimo (apenas o necessário para contextualizar), fundamentação que responde ao pedido com precisão, dispositivo que resolve — não anuncia que resolveu.

**Sentença:** relatório cronológico e objetivo dos atos relevantes (não de todos os atos). Fundamentação que separa questões preliminares de mérito. Dispositivo completo: procedência/improcedência + honorários + custas + recurso cabível.

**Regra geral para todos:** nenhum ato processual precisa ser narrado duas vezes no mesmo documento.

---

## Referência de padrões de IA

Para a Etapa 3, leia: `references/padroes-ia.md`

Contém o checklist completo de padrões a remover. Use como filtro final, nunca como ponto de partida.

---

## Minutas judiciais
A minuta é redigida na voz do magistrado que assina. Siga `assessor/references/regras-redacao-minuta.md`: sem vocabulário de leitura ou de IA, sem tom de assessor, linguagem direta, fundamentação conforme art. 489, § 1º, do CPC.
