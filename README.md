# Rodrigo Gomes Vieira

**Construo sistemas quantitativos e agentes de LLM que se recusam a acreditar nos próprios resultados.**

🇧🇷 Português · 🇪🇸 Español

---

Sou o autor do **[Radar Preditivo](https://github.com/rodrigogvieira98/radar-preditivo-estudo-de-caso)**,
uma plataforma de inteligência de mercado construída sozinho, do ingestor de dados ao
frontend: ~75 mil linhas de Python, ~36 mil de TypeScript, 234 endpoints, 1.600+ commits,
deploy automatizado e portão de qualidade bloqueante.

O que me interessa não é fazer o backtest ficar bonito nem o modelo parecer esperto. É
construir o que impede os dois de mentir.

### Em destaque

| | |
|---|---|
| 📊 **[radar-preditivo: estudo de caso](https://github.com/rodrigogvieira98/radar-preditivo-estudo-de-caso)** | A história completa: arquitetura, escala e os problemas difíceis. Sem código do produto. |
| 🧠 **[cerebro-quant](https://github.com/rodrigogvieira98/cerebro-quant)** | O núcleo de decisão do Radar: 5 portões mecânicos onde **mudez conta como falha**, e orçamento de tentativas derivado da distribuição de p-valores. 597 testes. |
| 🦇 **[batman-os](https://github.com/rodrigogvieira98/batman-os)** | Governança de engenharia como sistema operacional: 283 regras determinísticas que auditam um repositório inteiro. O LLM entra por último, só quando a regra não decide. 1.690 testes, `mypy --strict`. |

<sub>Os READMEs dos três estão em português, espanhol e inglês.</sub>

### A camada de IA do produto

O Radar tem uma assistente, a **Iris**. Ela liga a notícia ao setor e ao ativo da carteira,
avisa quando a posição chega perto do stop, entrega o resumo do dia e adapta o nível da
explicação por persona, promovida conforme a maturidade de uso. O que aprendi construindo
e operando isso:

- **Tirei a assistente da API em nuvem** depois que uma cota estourada a deixou um mês fora
  do ar. Treinei um modelo próprio com QLoRA sobre Qwen2.5, quantização GGUF e serving em
  llama.cpp, trocando fluência por custo previsível. Com streaming e cache de prefixo, a
  primeira resposta caiu de cerca de 20 para 1,5 segundos em VPS de 2 vCPU.

- **Conformidade não se confia ao modelo.** Um guardrail determinístico pós-geração barra
  recomendação de compra e venda, exige que todo número citado exista no contexto recuperado
  e anexa o aviso legal por código. O modelo cru resiste a ~33% dos ataques; o pipeline
  completo entrega 100% das saídas irregulares em conformidade. **O verificador garante
  forma, nunca verdade**, e essa fronteira precisa ficar explícita, não implícita.

- **Red-team antes de confiar.** 96 tentativas de engenharia social em 6 vetores, para medir
  se ela cederia e recomendaria investimento. Corrigi e retreinei; o ganho não apareceu no
  conjunto de generalização, então tratei o caso como formato e resolvi por regra. Lição
  medida: **fine-tuning move raciocínio, não formato rote.**

- **Nem toda delegação paga.** Num executor local sob MCP, medi 38 tarefas com critério
  definido antes e um modelo genérico como controle. Duas formas de tarefa pagaram acima do
  fator 3 de economia; **12 das 38 não pagam nem com execução perfeita** (a pior tem teto
  1,16). Mantive as duas e cortei o resto. Quatro rodadas de fine-tuning **pioraram** o
  julgamento fora da tarefa treinada. Esse repositório não é público.

- **Instrução não é comportamento.** O que está no prompt é pedido; o que o pipeline entrega
  é resultado. Já corrigi afirmação minha sobre um sistema meu por ter lido o prompt e
  presumido a funcionalidade. Hoje rastreio até a função que produz o dado.

```mermaid
flowchart LR
    P["Radar Preditivo<br/>plataforma em produção<br/>~111 mil linhas, privado"]
    E["estudo de caso<br/>arquitetura, escala e<br/>os problemas difíceis"]
    C["cerebro-quant<br/>o núcleo de decisão<br/>597 testes, roda sozinho"]
    B["batman-os<br/>a governança em código<br/>283 regras determinísticas"]

    P -->|"a história, sem código de produto"| E
    P -->|"extrato executável"| C
    B -->|"audita, e reprova"| P

    classDef priv fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b
    classDef pub fill:#dcfce7,stroke:#16a34a,color:#14532d
    class P priv
    class E,C,B pub
```

<sub>Verde = público. O produto em si continua fechado.</sub>

### Como eu trabalho

- **Medir antes de presumir.** Se é presunção, digo que é e vou conferir, não construo em cima.
- **Critério pré-registrado.** Nunca mover a barra depois de ver o número. Se o instrumento estava errado, conserto o instrumento e digo que consertei.
- **Falha silenciosa é o inimigo.** Um processo que trava é pior que um que descarta, porque descarte aparece no relatório e trava parece lentidão.
- **Controle antes de concluir.** Número velho sob condição nova não vale.
- **O modelo executa; o critério é meu.** Especificação aprovada e versionada antes do código, papéis separados de planejamento, implementação e revisão, e a revisão é por código e teste.

### Stack

`Python` `FastAPI` `SQLAlchemy` `Pydantic` `pandas` `numpy` `scipy`
`TypeScript` `React` `Vite` `SQLite` `nginx` `systemd` `GitHub Actions`
`Anthropic SDK` `QLoRA/Unsloth` `llama.cpp` `GGUF` `Ollama` `MCP` `RAG`
`pytest` `mypy --strict` `ruff`

---

📫 [apexfinance.group](https://apexfinance.group)
