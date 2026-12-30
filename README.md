# DevConductor

**Um kit de plugins para o Claude Code que organiza o desenvolvimento com agentes de IA: quem faz cada tarefa, com qual modelo e com quais instruções.**

Junta projetos abertos conhecidos (skills e agentes da comunidade) com uma camada própria de roteamento de modelo, memória, medição de custo e segurança. Uso no dia a dia nos meus próprios projetos, inclusive em landing pages de clientes.

> Este repositório é só a **apresentação** do projeto. O código é privado (veja o fim da página).

![JavaScript](https://img.shields.io/badge/JavaScript-Node_22-F7DF1E?logo=javascript&logoColor=black)
![Claude Code](https://img.shields.io/badge/Claude_Code-plugins-D97757)

---

## Números

| | |
|---|---|
| **7** plugins | núcleo, landing pages, telas de sistema, estúdio de movimento, segurança, banco e mapa do código |
| **10** agentes por função | cada um com modelo e nível de esforço próprios; só existe agente que sabe, usa ou deixa de ver algo diferente |
| **32** skills | instruções prontas por assunto, que só entram na conversa quando o assunto aparece |
| **2.500+** testes | rodados no computador antes de cada envio |
| **970+** envios de código | desde outubro de 2026 |

---

## Como uma tarefa anda

```mermaid
flowchart LR
    P["Pedido"] --> PL["Planejador<br/>(modelo mais forte)"]
    PL --> EX["Executor"]
    PL -.->|"parte simples<br/>e já decidida"| SI["Tarefas simples<br/>(modelo mais barato)"]
    EX --> RV["Revisor"]
    SI --> RV
    RV -->|"achou falha"| EX
    RV --> TS["Testador"]
    TS --> PB["Publicação<br/>(só com pedido)"]
```

Planejar, executar, revisar e decidir a estrutura ficam com o modelo mais forte. Pesquisa, tarefas mecânicas e testes de tela vão para modelos mais baratos. Assim o custo acompanha a dificuldade de cada parte, e não a do pedido inteiro.

---

## O que ele faz

| Parte | Para que serve |
|---|---|
| Agentes por função | planejar, executar, revisar, pesquisar, testar: cada um com o modelo que a tarefa pede |
| Crítico que não viu o trabalho | quem julga uma tela não sabe como ela foi feita |
| Contexto sob medida | liga só os plugins que o projeto usa |
| Medição de custo | mostra quanto cada sessão e cada modelo gastou |
| Mais de uma IA | o Claude planeja e confere, o Codex constrói e revisa, o Gemini dá uma terceira opinião |
| Segurança | varredura de segredos, de código e de skills de terceiros |
| Memória | a próxima conversa começa de onde a anterior parou |
| Site conferido como uma pessoa usaria | scripts abrem a página, rolam, clicam e medem antes de publicar |

---

## Estrutura

```mermaid
flowchart TB
    N["Núcleo<br/>agentes, memória, roteamento, publicação"]
    N --> LP["Landing pages"]
    N --> UI["Telas de sistema"]
    N --> MV["Estudo de movimento"]
    N --> SEG["Segurança"]
    N --> BD["Banco"]
    N --> MAPA["Mapa do código"]
```

O núcleo vale em todo projeto; os outros plugins ligam conforme o que o projeto é.

---

## O que acontece entre o pedido e a entrega

```mermaid
sequenceDiagram
    actor U as Eu
    participant C as Conversa principal
    participant H as Ganchos
    participant X as Quem executa
    participant R as Quem revisa
    U->>C: pedido
    H-->>C: contexto do projeto e onde o trabalho parou
    C->>C: decide o tamanho e quem faz
    C->>X: ficha com arquivos, regra e o que é "pronto"
    X-->>C: mudança e testes
    C->>R: só o resultado, sem a história
    R-->>C: falhas, com o lugar exato
    C->>X: corrigir
    H-->>C: barra comando perigoso, segredo ou envio não conferido
    C-->>U: resultado e o que falta decidir
```

**Ganchos** são programas pequenos que rodam sozinhos em cada etapa. A regra importante vira gancho, porque instrução escrita pode ser esquecida e gancho não.

### Quem faz cada parte

```mermaid
flowchart TD
    Q{"Falta decidir<br/>alguma coisa?"}
    Q -->|"sim"| F["Modelo mais forte"]
    Q -->|"não"| M{"Precisa entender<br/>a regra?"}
    M -->|"sim"| E["Executor<br/>com a ficha pronta"]
    M -->|"não"| B["Modelo mais barato"]
    B -->|"falhou"| E
    E -->|"falhou duas vezes"| F
```

---

## Problemas reais e como resolvi

| Problema | Decisão | Por quê |
|---|---|---|
| Usar o modelo mais caro para tudo | Cada parte do pedido vai para o modelo que a dificuldade dela pede | O custo acompanha a parte, não o pedido inteiro |
| A IA aprova o próprio trabalho | Quem fez nunca é quem aprova, e o crítico não sabe como foi feito | Quem conhece a história da tela perdoa o defeito |
| Instrução demais atrapalha o agente | Um hook lê o projeto e liga só o que serve | Contexto limpo dá resposta melhor e mais barata |
| Skill de terceiro pode trazer código malicioso | Toda skill é verificada, inclusive os scripts dentro dela, antes de ser usada | Instrução de IA também é porta de entrada |
| A conversa enche e o assunto se perde | O ponto é salvo em arquivo e a próxima conversa retoma dele | O trabalho não depende da memória de uma sessão |
| Site que passa no teste e está feio no uso | Scripts usam a página como uma pessoa: rolam, clicam, usam teclado e celular | Teste de código não vê letra cortada nem botão coberto |

---

## Qualidade

- **Mais de 2.500 testes** com `node --test`, rodados no computador antes de cada envio, inclusive testes no navegador (celular, larguras e movimento reduzido).
- Cada plugin passa pela validação oficial do Claude Code; um teste barra plugin alterado sem versão nova.
- Arquivos de terceiros só entram com origem, commit e licença registrados.

---

## Sobre o código

O código é **privado**. Em entrevista, mostro o kit funcionando, a estrutura e trechos do código.

Contato: [LinkedIn](https://www.linkedin.com/in/neemiasjls/)
