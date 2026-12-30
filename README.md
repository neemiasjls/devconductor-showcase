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
| **2.500+** testes | rodados no computador antes de cada envio |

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

### Agentes por função com roteamento de modelo
Agentes (planejador, executor, revisor, pesquisador, testador, auditor de segurança, artista de cena 3D e outros), cada um com o modelo e o esforço que a função pede.

### Crítico que não viu o trabalho
Imagem, seção ou página é julgada por um agente novo a cada volta, que não sabe como foi feita nem a nota anterior. Ele compara com a referência na mesma régua e aponta só o ponto mais fraco.

### Contexto sob medida
Um hook lê os arquivos do projeto (`.csproj`, `package.json`, `pom.xml`, `.py`...) e liga **só** os plugins que servem a ele. O agente não carrega instruções do que o projeto nem usa.

### Medição de uso e custo
Soma tokens por sessão e por modelo, incluindo os subagentes, sem contar a mesma resposta duas vezes. Também mede quanto cada plugin pesa no contexto.

### Verificação de segurança de skills
Toda skill nova passa por um verificador (adaptado do da Sentry) que lê scripts em subpastas, em Node e PowerShell, antes de ser usada. Outro hook confere o que já está instalado.

### Mais de uma IA no mesmo trabalho
O Claude planeja, decide e confere. O Codex (OpenAI) revisa as mudanças importantes e também constrói partes já decididas, com o modelo escolhido pela criticidade. O Gemini (Google) entra como terceira opinião em revisões pontuais. Quem fez nunca é quem aprova.

### Segurança dos projetos
Varredura de segredos e de código inseguro (separando o que está versionado do que é só local e juntando o mesmo segredo num achado só), auditoria do projeto (OWASP, dependências, segredos) e um roteiro de teste de invasão contra o sistema rodando na própria máquina.

### Memória e continuidade
Retomada entre sessões (onde paramos, o que falta) e troca de turno com outra ferramenta de IA quando o limite de uso acaba. Quando a conversa fica longa, o kit salva o ponto e avisa a hora de limpar, e a próxima começa de onde a anterior parou.

### Site conferido como uma pessoa usaria
Antes de publicar, scripts abrem a página no navegador, rolam quadro a quadro, usam só o teclado, passam o mouse e medem várias larguras. Procuram botão coberto, link morto, letra cortada no meio da animação e movimento em excesso.

### Publicação com vitrine
Envia o repositório e, quando o projeto pede, gera uma vitrine pública separada, sem histórico e com varredura de dados sensíveis antes de publicar. Sites publicados saem com cabeçalhos de segurança (CSP) e a publicação é barrada se o build levar `.git`, `.env` ou mapas de código.

### Licenças em ordem
Cada arquivo de terceiros tem origem, commit e licença registrados, com crédito no `NOTICE`.

---

## Plugins

| Plugin | O que tem |
|---|---|
| **núcleo** | agentes por função, memória, publicação, roteamento de modelo e verificação de segurança |
| **banco** | boas práticas de Postgres, selecionadas de projeto aberto |
| **segurança** | código seguro no backend e no frontend, varredura de segredos e de código, auditoria (OWASP, dependências) e teste de invasão local |
| **landing pages** | fluxo completo de landing page, da coleta à publicação, com skills de design travadas por etapa, crítico visual e cenas 3D no Blender |
| **estúdio de design** | estudos de movimento em React + GSAP, testados no computador, no celular e com movimento reduzido |
| **telas de sistema** | telas em React prontas para adaptar (resumo, cadastro, pedidos, contas, agenda, quadro e relatório), com padrões brasileiros testados (CPF, CNPJ, CEP, dinheiro, datas), e 53 paletas de cor numa galeria para ver, mudar e copiar |
| **mapa do código** | grafo do código que o agente consulta antes de abrir dezenas de arquivos |

O método de trabalho (conversa inicial, causa antes do conserto, teste antes do código e prova) é do próprio kit.

---

## Qualidade

- **Mais de 2.500 testes** com `node --test`, rodados no computador antes de cada envio, inclusive testes no navegador (celular, larguras e movimento reduzido).
- Cada plugin passa pela validação oficial do Claude Code; um teste barra plugin alterado sem versão nova.
- Arquivos de terceiros só entram com origem, commit e licença registrados.

---

## Sobre o código

O código é **privado**. Mostro a estrutura e trechos em entrevista.

Contato: [LinkedIn](https://www.linkedin.com/in/neemiasjls/)
