# 🎬 Projeto de Grafos — Filmes, Atores e Gêneros

Este projeto foi desenvolvido como exercício prático de modelagem de dados em **banco de grafos** utilizando Cypher.  
A proposta é representar relações entre **atores**, **filmes** e **gêneros**, permitindo explorar conexões e realizar consultas.

---

## 🧠 Objetivo

Construir um grafo simples que permita:

- Identificar quais atores atuaram em cada filme  
- Relacionar filmes aos seus gêneros  
- Explorar conexões entre atores e filmes  
- Executar consultas em banco de grafos  

O foco é entender a lógica de grafos: **nós + relacionamentos + queries**.

---

## 🗂 Modelagem do Grafo

### Nós
- `Actor` → atores  
- `Movie` → filmes  
- `Genre` → gêneros  

### Relacionamentos
- `ACTED_IN` → (Actor → Movie)  
- `IN_GENRE` → (Movie → Genre)  

---

## ⚙️ Tecnologias utilizadas

- Neo4j  
- Cypher Query Language  
- Modelagem de dados em grafos  

---

## 🚀 Como executar

1. Abrir o Neo4j Browser  
2. Copiar o conteúdo do arquivo `.txt` ou `.cypher`  
3. Executar os comandos  
4. Visualizar o grafo  
5. Testar as consultas  

---

## 🔎 Consultas de exemplo

**Filmes de um ator**
```cypher
MATCH (a:Actor {nome:"Leonardo DiCaprio"})-[:ACTED_IN]->(m)
RETURN m
```

**Filmes por gênero**
```cypher
MATCH (m:Movie)-[:IN_GENRE]->(g:Genre {nome:"Drama"})
RETURN m
```

**Visualizar o grafo completo**
```cypher
MATCH (n) RETURN n
```

---

## 🎯 Aprendizados

Este projeto demonstra:

- Criação de nós e relacionamentos em banco de grafos  
- Uso das principais instruções Cypher: `CREATE`, `MATCH` e `MERGE`  
- Execução de consultas para explorar conexões entre dados  
- Estrutura básica de modelagem em grafos (atores, filmes e gêneros)  
- Compreensão de como entidades se conectam por meio de relacionamentos  

Também permite praticar:

- Visualização de grafos no Neo4j  
- Navegação entre nós conectados  
- Pensamento orientado a relações (em vez de tabelas tradicionais)  
- Escrita de queries para responder perguntas sobre os dados  

---

## 🔮 Possíveis expansões

O modelo pode evoluir facilmente para algo mais robusto:

- Múltiplos atores por filme  
- Diretores e estúdios  
- Notas e avaliações de usuários  
- Recomendações de filmes  
- Relações entre atores que já trabalharam juntos  
- Identificação de atores mais conectados (centralidade)  
- Caminho mais curto entre dois atores  

---

## 🧩 Conclusão

Grafos são especialmente úteis quando o objetivo é entender **relações**.  
Mesmo um conjunto pequeno de dados já permite visualizar conexões, identificar padrões e realizar análises interessantes.

Este projeto serve como base para estudos em:

- Bancos de dados orientados a grafos  
- Modelagem de dados conectados  
- Análise de redes  
- Projetos futuros com dados mais complexos  
