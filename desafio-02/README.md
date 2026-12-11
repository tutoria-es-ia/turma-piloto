# Desafio 02 — Da dor à primeira fatia

> **Engenharia de Software na Era da IA** · Semana 2: Do problema ao produto

Na semana 1, a sua prova de conceito mostrou que as regras se sustentam. Agora o cliente quer **usar**.

Seu trabalho nesta semana é achar a dor real de **um** usuário, decidir o que entra agora e o que espera, quebrar o produto em fatias e entregar a primeira funcionando, usada por alguém que não é você.

O **MVP** (produto mínimo viável) é o que vai ao ar no fim. A **fatia 1** é o primeiro pedaço dele: pequena o bastante para ficar pronta numa semana, de verdade o bastante para alguém usar e dar feedback. É esse feedback que decide a fatia 2.

> **A fatia 1 não é uma PoC, nem uma fase de exploração. É implementação: o cliente está pagando por ela.**

**Prazo:** PR aberto até quinta, 23h59 · **Defesa:** sexta, na aula

---

## 1. Antes de tudo: um mini desafio

Antes de escrever stories e critérios, pegue **um pedaço pequeno** do seu sistema, uma ação só (por exemplo, mostrar uma lista na tela), e entenda como ele seria implementado de verdade:

- **Com o quê?** Linguagem, framework, onde os dados ficam. Isso é a sua *stack*.
- **Quais são as caixas grandes?** Tela (front-end), servidor (back-end), dados, e uma ou duas camadas dentro delas.
- **Por onde a ação passa?** A tela faz uma requisição, o servidor aplica as regras, consulta os dados e devolve a resposta.
- **Onde está cada passo no código?**

Use a IA para responder boa parte disso. O que vale é você entender no **nível médio**: não cada linha, mas o caminho e onde mora cada parte. O resultado vira a entrega [2.5](#25-stack-e-caixas).

Mudou de tema ou a sua PoC ficou grande demais? Pode recomeçar, e este é o momento: comece por este mini desafio. Tema próprio novo: registre numa issue com o modelo **Tema próprio**.

---

## 2. O que entregar

Tudo fica no **repositório do seu produto** (veja [Como entregar](#4-como-entregar)).

As peças se encadeiam: o **problema** diz qual dor você vai atacar, o **escopo** decide o que entra agora, as **fatias** dizem em que ordem, a **fatia 1** é a primeira entrega de verdade, **stack e caixas** dizem como ela foi construída e o **diário** conta como você foi da story ao código.

### 2.1 O problema

- **Um usuário e uma dor.** O seu tema tem mais de um tipo de usuário: escolha um, e os outros esperam. Vista a pele dele.
- **Pergunte “pra quê?”** do pedido até chegar no cerne da dor, e registre essa escada. Se a dor for grande demais, ataque um pedaço dela.
- **Escreva a dor numa frase que dá para conferir.**

> Na aula, a Márcia pediu um painel de vendas com gráficos e filtros. Perguntando “pra quê?”, a dor apareceu: *segunda às 8h, os números das cinco lojas ainda não chegaram*. O painel resolvia a tela; a dor estava nos dados.

### 2.2 O escopo

- A **lista de desejos** do cliente: tudo o que ele pediu ou pediria. Inclua o que ele citou no pedido, mesmo o que você acha desnecessário.
- Cada item vai para **agora** ou **depois**, e **cada um tem um motivo**. Depois não é nunca.

> Na aula: “gráficos” foi para depois, porque o total já responde à pergunta de segunda. “Abrir no celular” ficou para agora, e uma mensagem já resolve.

### 2.3 As fatias

- De **3 a 5 stories**, na ordem em que você entregaria.
- Cada story é uma **fatia vertical**: atravessa tela, regras e dados, por mais fina que seja.
- Formato: **Como** \<quem\>, **quero** \<o quê\>, **para** \<pra quê\>.
- **Critérios de aceitação** numerados (C1, C2...), no formato **Dado** \<situação\>, **quando** \<ação ou momento\>, **então** \<resultado que dá para conferir\>. Pelo menos um **caso de borda**.
- **As stories 1 e 2 são caprichadas**, com todos os critérios. **As stories 3, 4 e 5 podem ser rascunho**: se ainda não dá para pensar nos critérios, deixe em branco.

> **Exemplo da aula**
> Como **Márcia, dona das padarias**, quero **receber toda segunda às 8h o total vendido por loja na semana**, para **decidir a produção sem ligar para ninguém**.
> - **C1.** Dado que as cinco lojas mandaram a planilha, quando der segunda 8h, então chega o total por loja e o geral.
> - **C2.** Dado que uma loja não mandou, quando der segunda 8h, então ela aparece “sem dados”, nunca R$ 0. *(caso de borda)*

### 2.4 A fatia 1 funcionando

Implemente a **story 1**.

- **Uma tela simples e os dados num arquivo.** A tela é o mínimo para o usuário fazer o que a story pede. Os dados ficam num arquivo (JSON, CSV ou o que fizer sentido) em vez de num banco; o banco de verdade chega na semana 3.
- **Alguém que não é você consegue usar**, seguindo o README do repositório.
- **Nem menos, nem mais.**
  - *Nem menos:* todo critério da story 1 passa, rodado de verdade.
  - *Nem mais:* nada que nenhuma story pediu. A IA colocou uma tela de login, um gráfico, um cadastro? Tira. Se veio pronto com o framework, o chamado *boilerplate* (não conhece o termo? pesquise), pode ficar. A estrutura mínima para a fatia 1 funcionar também pode. Explique os dois casos no diário.
- **Para cada critério: onde está no código e como você conferiu.**

| Critério | Onde está no código | Como conferi |
|---|---|---|
| C1 — ... | `<arquivo>`, `<função>` | ... |
| C2 — ... | ... | ... |

Não conseguiu cobrir algum critério? Escreva o motivo na tabela.

### 2.5 Stack e caixas

O resultado do mini desafio, agora para a fatia 1:

- **A stack:** linguagem, framework e onde os dados ficam, com o motivo de cada escolha.
- **As caixas grandes:** tela, servidor e dados, e uma a três camadas dentro delas, cada uma com o que faz. As caixas pequenas a IA define seguindo boas práticas; **as grandes você comanda.**
- **O caminho da story 1 pelas caixas:** da ação do usuário até a resposta, e onde está no código cada passo.
- **Diga isso à IA.** O agente segue uma linha que você definiu, nem que seja “TypeScript e React”. Um bom lugar para isso é um arquivo de contexto no repositório (`AGENTS.md`, `CLAUDE.md`).

### 2.6 Diário de construção

Continua o da semana 1, agora da story ao código. Para cada iteração:
- **O que você pediu**, e que story e critérios você deu como contexto.
- **O que veio**, em resumo.
- **O que bateu e o que não bateu:** critério que não passou, coisa que nenhuma story pediu.
- **O que você fez**, e por quê.

**Sinta o custo.** Registre quanto tempo a story 1 levou, quantas idas e voltas foram, o que a IA fez sozinha e onde ela precisou de você.

O diário precisa mostrar pelo menos:
- um momento em que a IA fez algo que nenhuma story pediu, e o que você fez com isso;
- um critério que não passou de primeira, e como você descobriu.

---

## 3. Regras do jogo

- **IA liberada.** Mas na defesa quem explica é você.
- **Código no GitHub, com commits.** Commits pequenos, com uma mensagem que diz o que mudou.
- **Leia tudo. Cada item deste enunciado é entregue ou justificado.** Não fazer alguma coisa é permitido, se você defender o motivo, nem que seja “não deu tempo”. Passar reto, não. Atenção aos detalhes faz parte da engenharia: é o mesmo cuidado de garantir que todo critério de aceitação foi coberto.
- **Linguagem livre**, mas definida por você e dita à IA.
- **Funcionar não é suficiente.** Você precisa saber o que construiu, por que funciona, como verificou e onde pode falhar.

---

## 4. Como entregar

Antes de começar, atualize o seu fork (botão **Sync fork** no GitHub).

### No repositório do seu produto
1. O mesmo repositório da semana 1. Mudou de tema? Pode ser um repositório novo; diga isso na ficha.
2. Coloque lá o código, os documentos da seção 2 e um README que explique como rodar a fatia 1.
3. Marque a versão entregue com uma tag:
   ```bash
   git tag semana-02
   git push origin semana-02
   ```
   Precisou corrigir algo antes do prazo? Crie `semana-02-v2` e atualize o link na ficha.

### No repositório da turma
4. Copie [`desafio-02/entregas/_modelo.md`](entregas/_modelo.md) para `desafio-02/entregas/<seu-usuario-do-github>.md` e preencha.
5. Abra um **pull request** com o título `Entrega 02 — <seu usuário> — <tema>`.

A avaliação acontece nos comentários do PR. Depois da defesa, o PR é aceito e a sua ficha entra na galeria da turma.

---

## 5. Como vai ser avaliado

- [ ] O problema é de um usuário só, e a dor está numa frase que dá para conferir.
- [ ] Cada item do escopo foi para agora ou para depois, e cada um tem motivo.
- [ ] As stories são fatias verticais. As stories 1 e 2 têm critérios verificáveis, com pelo menos um caso de borda.
- [ ] A fatia 1 funciona da tela ao arquivo, e alguém que não é você consegue usar seguindo o README.
- [ ] A fatia 1 cobre exatamente a story 1: todo critério passa, e nada além. A tabela de critérios mostra isso.
- [ ] A stack e as caixas grandes estão definidas, e você sabe mostrar no código o caminho da story 1.
- [ ] O diário mostra as iterações e o custo da story 1.
- [ ] Tudo o que não foi entregue tem justificativa.

---

## 6. A defesa

Na sexta, cerca de 15 minutos por pessoa:
1. **Apresentação (5 min).** A dor, o escopo e a fatia 1 rodando. O tutor escolhe um critério, e você mostra ele passando e onde está no código.
2. **Feedback dos stakeholders (5 min).** *Stakeholder* é todo mundo cuja opinião pode mudar o rumo do produto: o cliente, o cliente do cliente, outro dev, quem paga a conta. Na defesa, o tutor e o colega fazem esse papel: usam a sua fatia 1 e dizem o que acharam. É o termômetro para a fatia 2.
3. **Exercício (5 min): “só mais uma coisinha”.** O cliente pede algo novo. Entra agora ou depois? Por quê? Que story muda?

---

## Ficha de entrega

O modelo está em [`entregas/_modelo.md`](entregas/_modelo.md). Copie, renomeie com o seu usuário do GitHub e preencha.

---

Dúvidas? Abra uma issue. O tutor dá pistas, não respostas.
