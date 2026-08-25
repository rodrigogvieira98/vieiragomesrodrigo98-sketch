# Rodrigo Gomes Vieira

**Construo sistemas quantitativos que se recusam a acreditar nos próprios resultados.**

🇧🇷 Português · 🇪🇸 Español · 🇺🇸 English — os READMEs dos três projetos abaixo estão nos três idiomas.

---

Sou o autor do **[Radar Preditivo](https://github.com/rodrigogvieira98/radar-preditivo-estudo-de-caso)**,
uma plataforma de inteligência financeira em produção — construída sozinho, do ingestor
de dados ao frontend: ~75 mil linhas de Python, ~36 mil de TypeScript, 234 endpoints,
1.600+ commits, deploy automatizado e portão de qualidade bloqueante.

O que me interessa não é fazer o backtest ficar bonito. É construir o que impede o
backtest de mentir.

### Em destaque

| | |
|---|---|
| 📊 **[radar-preditivo — estudo de caso](https://github.com/rodrigogvieira98/radar-preditivo-estudo-de-caso)** | A história completa: arquitetura, escala e os problemas difíceis. Sem código do produto. |
| 🧠 **[cerebro-quant](https://github.com/rodrigogvieira98/cerebro-quant)** | O núcleo de decisão do Radar: 5 portões mecânicos onde **mudez conta como falha**, e orçamento de tentativas derivado da distribuição de p-valores. 597 testes. |
| 🦇 **[batman-os](https://github.com/rodrigogvieira98/batman-os)** | Governança de engenharia como sistema operacional: 283 regras determinísticas que auditam um repositório inteiro. O LLM entra por último. 1.500+ testes, `mypy --strict`. |

```mermaid
flowchart LR
    P["Radar Preditivo<br/>plataforma em produção<br/>~111 mil linhas — privado"]
    E["estudo de caso<br/>arquitetura, escala e<br/>os problemas difíceis"]
    C["cerebro-quant<br/>o núcleo de decisão<br/>597 testes, roda sozinho"]
    B["batman-os<br/>a governança em código<br/>283 regras determinísticas"]

    P -->|"a história, sem código de produto"| E
    P -->|"extrato executável"| C
    B -->|"audita — e reprova"| P

    classDef priv fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b
    classDef pub fill:#dcfce7,stroke:#16a34a,color:#14532d
    class P priv
    class E,C,B pub
```

<sub>Verde = público. O produto em si continua fechado.</sub>

### Como eu trabalho

- **Medir antes de presumir.** Se é presunção, digo que é e vou conferir — não construo em cima.
- **Critério pré-registrado.** Nunca mover a barra depois de ver o número. Se o instrumento estava errado, conserto o instrumento e digo que consertei.
- **Falha silenciosa é o inimigo.** Um processo que trava é pior que um que descarta, porque descarte aparece no relatório e trava parece lentidão.
- **Controle antes de concluir.** Número velho sob condição nova não vale.

### Stack

`Python` `FastAPI` `SQLAlchemy` `Pydantic` `pandas` `numpy` `scipy`
`TypeScript` `React` `Vite` `SQLite/PostgreSQL` `nginx` `systemd` `GitHub Actions`
`Anthropic SDK` `pytest` `mypy --strict` `ruff`

---

📫 [apexfinance.group](https://apexfinance.group)
