# Portal de Plantões

**Portal nacional de gestão de plantões e disponibilidade técnica, com mapa interativo por estado e histórico de escalas.**

`Google Apps Script` `Google Sheets` `HTML/CSS/JS`

> Ferramenta de uso interno. Este repositório apresenta o case; código e dados da empresa não são publicados.

---

## Problema
Os plantões de fim de semana eram divulgados em **grupos de WhatsApp**: cada regional postava à mão o nome e o telefone dos técnicos escalados.
- A informação ficava perdida nas conversas
- Era difícil saber rapidamente quem estava de plantão em cada região
- Não havia histórico nem padrão entre as regionais

## Solução
Uma plataforma única onde cada regional cadastra seus plantonistas e qualquer pessoa da operação consulta pelo mapa.
- Cadastro e gestão dos técnicos de plantão, com telefone de contato
- **Mapa interativo do Brasil:** clicar no estado mostra os profissionais escalados naquele território
- Consulta de disponibilidade por regional e por estado
- Campo de observações operacionais
- Histórico de escalas armazenado

## Arquitetura

```mermaid
flowchart LR
    R[Responsáveis regionais] -->|cadastram escala| W[Web App<br/>Apps Script]
    W --> S[(Google Sheets<br/>escalas + histórico)]
    U[Operação / atendimento] -->|clica no estado| M[Mapa interativo]
    M --> W
```

## Impacto
- Processo informal de WhatsApp trocado por uma ferramenta estruturada
- Disponibilidade dos técnicos centralizada e consultada em segundos
- Histórico rastreável de escalas e observações
- Gestão de plantões padronizada entre as regionais
- Mais visibilidade da capacidade de atendimento nos fins de semana

## Autor
Rodrigo Silva · [LinkedIn](https://www.linkedin.com/in/rodrigosilva-ops)
