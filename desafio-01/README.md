# Desafio 01 — Do pedido ao modelo

> **Engenharia de Software na Era da IA** · Semana 1: Aprender a abstrair

Um cliente te manda uma mensagem curta pedindo um sistema. A mensagem parece clara, mas deixa um monte de coisa de fora.

Seu trabalho nesta semana ainda não é construir o sistema: é **entender** o sistema. Decompor o pedido, decidir o que ele não diz, imaginar as camadas que vão ser precisas e construir uma prova de conceito que mostre que o seu modelo se sustenta.

O tema que você escolher aqui é o começo do seu **projeto de portfólio**. Ele vai evoluir nas próximas sete semanas, um desafio por vez.

**Prazo:** PR aberto até quinta, 23h59 · **Defesa:** sexta, na aula

---

## 1. Escolha um pedido

Os pedidos são incompletos de propósito. Descobrir o que eles não dizem faz parte do desafio.

### Bolão
> "Todo campeonato a gente faz bolão na firma e eu conto os pontos na mão. Queria algo que calculasse os pontos de cada um e mostrasse o ranking."

### Agenda
> "Sou barbeiro, trabalho sozinho e às vezes marco dois clientes no mesmo horário. Queria que o cliente visse os horários livres e marcasse."

### Pelada
> "Toda quinta é a mesma briga: quem confirmou, quem ficou de fora e time desequilibrado. Queria algo que fechasse a lista e sorteasse os times."

### Fidelidade
> "Tenho uma cafeteria com cartão de carimbo e o pessoal vive perdendo. Queria trocar por pontos: comprou, acumula, troca por um café."

### Empréstimo
> "No meu prédio o pessoal empresta furadeira, escada, cadeira de praia... e ninguém sabe com quem está. Queria controlar quem pegou o quê e até quando."

### Seja o seu próprio cliente
Tem um problema seu que daria um bom sistema? Pode usar. Escreva o pedido em até três frases, como se você fosse o cliente, e abra uma **issue** neste repositório usando o modelo **Tema próprio**. Comece depois do ok do tutor.

Para ser aprovado, o tema precisa ter:
- regras que podem mudar;
- mais de um tipo de usuário;
- dados que precisam ficar guardados.

---

## 2. O que entregar

Tudo fica no **repositório do seu produto** (veja [Como entregar](#4-como-entregar)).

As peças se encadeiam: o **modelo** diz o que o sistema faz, o **mapa** imagina onde cada coisa vai morar, a **prova de conceito** mostra que o modelo se sustenta, os **cenários** verificam e o **diário** conta como você foi do modelo ao código.

### 2.1 Modelo do problema
- **Entradas, regras, saídas e responsabilidades** do sistema. Numere as regras (R1, R2...) para poder citá-las depois.
- **Triagem** do que o pedido não diz, em duas colunas: *pode ignorar neste nível* e *precisa decidir agora*. Critério: se muda entradas, regras ou saídas, não dá para ignorar.
- **Cada decisão justificada.** Por exemplo: "Decidi que empate no ranking é desfeito por X, porque Y."

Formato livre: texto, tabela, diagrama.

> Pergunta para guiar: *o que estamos tentando resolver, e quais detalhes podemos ignorar neste nível?*

### 2.2 Mapa de camadas (hipótese)
Na aula, o racha da conta parou em três caixas: Tela, Regras e Dados. Aqui, desça um nível: **o que seria cada caixa de verdade?**

- Desenhe o sistema completo, da pessoa usando até onde o dado fica guardado. Inclua peças de fora do app, se o sistema precisar delas (mensagens, e-mail, serviços externos, algo que dispara sozinho em um horário).
- Para cada camada: o que ela faz, que dados entram e saem e quais responsabilidades do seu modelo ficam nela.
- Escolha **uma ação** do usuário e acompanhe essa ação camada por camada, da ida até a resposta voltar.
- Marque no mapa o que a sua prova de conceito implementa. O resto ainda é imaginado, e tudo bem.

Ninguém espera que você acerte a arquitetura agora: é uma hipótese, e você vai voltar a ela na semana 3. Mas **toda camada precisa de um motivo para existir**. Se a IA sugerir uma arquitetura enorme, você precisa saber explicar cada peça, ou cortar.

### 2.3 Prova de conceito
**Para que ela existe.** O seu modelo é uma afirmação: "o sistema funciona assim". A prova de conceito é como você testa essa afirmação. Se a abstração foi bem feita, a PoC sai quase como uma tradução direta do modelo para código. Onde isso não acontecer, você descobriu alguma coisa.

**Ela cobre exatamente o que você identificou. Nem menos, nem mais.**
- Toda regra do modelo aparece na PoC.
- A PoC não faz nada que o modelo não decidiu. Se a IA colocou uma regra que você não pediu, ou ela vira uma decisão no modelo, ou sai do código.
- Se, construindo, você perceber algo que o modelo não previa, volte e atualize o modelo. Isso não é erro: é a abstração sendo testada.

**Como mostrar isso:** uma tabela que liga cada regra do modelo ao código que a implementa e aos cenários que a verificam.

| Regra do modelo | Onde está no código | Cenários |
|---|---|---|
| R1 — ... | `<arquivo>`, `<função>` | C1, C3 |
| R2 — ... | ... | C2 |

**Requisitos técnicos**
- Só a camada de regras: sem tela, sem banco, sem login.
- Roda no terminal, com um comando descrito no README do seu repositório.
- As regras ficam separadas da entrada e da saída: a parte que calcula não lê o teclado nem imprime nada. Ela recebe dados e devolve dados.

### 2.4 Cenários
- Pelo menos **5 cenários** no formato *entrada → saída esperada*, numerados (C1, C2...).
- Pelo menos **2 casos de borda** (aquela situação em que o cliente não pensou).
- Mostre que você rodou cada um e que a saída bateu. Se não bateu, conte o que fez.

### 2.5 Diário de construção
É aqui que aparece **como você usou a abstração para chegar à prova de conceito**. Registre as iterações, do primeiro pedido à IA até a versão entregue. Para cada iteração:
- **O que você pediu**, e que parte do modelo você deu como contexto.
- **O que veio**, em resumo.
- **O que bateu e o que não bateu com o modelo:** regra faltando, regra inventada, interpretação diferente.
- **O que você fez:** corrigiu o código, mudou o pedido ou mudou o modelo. E por quê.

Não precisa colar conversas inteiras: o que importa são as decisões. O diário precisa mostrar pelo menos:
- um momento em que a IA decidiu uma regra que você não tinha decidido;
- uma correção guiada pelo modelo: você sabia que o resultado estava errado porque o modelo dizia outra coisa.

Se a construção revelou um buraco no modelo, conte como você o fechou.

---

## 3. Regras do jogo

- **IA liberada.** Use à vontade. Mas na defesa quem explica é você.
- **Linguagem livre.** Escolha a que quiser. Se mais para frente fizer sentido trocar, troque: refatorar faz parte do dia a dia.
- **Sem tela, sem banco, sem login.** Eles chegam nas próximas semanas. Agora o foco é o modelo e as regras.
- **Funcionar não é suficiente.** Você precisa saber o que construiu, por que funciona, como verificou e onde pode falhar.

---

## 4. Como entregar

### No repositório do seu produto
1. Crie um repositório no seu GitHub para o produto. Ele é o seu portfólio: dê um nome de produto, não `desafio-01`.
   - Pode ser **público** ou **privado**.
   - Se for privado, convide o tutor como colaborador: [@Hercilio1](https://github.com/Hercilio1) (herciliomartins@gmail.com). Os colegas não vão conseguir abrir o seu link na galeria.
2. Coloque lá o código, os documentos da seção 2 e um README que explique como rodar.
3. Quando estiver pronto, marque a versão entregue com uma tag:
   ```bash
   git tag semana-01
   git push origin semana-01
   ```
   Precisou corrigir algo antes do prazo? Crie `semana-01-v2` e atualize o link na ficha.

### No repositório da turma
4. Faça um **fork** do [repositório da turma](https://github.com/tutoria-es-ia/turma-piloto). O mesmo fork serve para todos os desafios.
5. Copie [`desafio-01/entregas/_modelo.md`](entregas/_modelo.md) para `desafio-01/entregas/<seu-usuario-do-github>.md` e preencha.
6. Abra um **pull request** com o título `Entrega 01 — <seu usuário> — <tema>`.

A avaliação acontece nos comentários do PR. Depois da defesa, o PR é aceito e a sua ficha entra na galeria da turma.

> Nunca usou Git ou fork? Pode pedir ajuda à IA, mas entenda cada comando antes de rodar.

---

## 5. Como vai ser avaliado

- [ ] As decisões estão explícitas no modelo, e não só escondidas no código.
- [ ] O mapa de camadas é coerente com o modelo: cada regra e cada dado têm um lugar, e cada camada tem um motivo.
- [ ] A prova de conceito cobre exatamente o modelo: toda regra está lá, e nada além do que foi decidido. A tabela de regras mostra isso.
- [ ] Qualquer pessoa consegue rodar a prova de conceito seguindo o README.
- [ ] Os cenários batem com o que a prova de conceito faz.
- [ ] As regras estão separadas da entrada e da saída.
- [ ] O diário mostra as iterações da construção: o que divergiu do modelo e o que você fez a cada vez.

---

## 6. A defesa

Na sexta, cada um tem alguns minutos:
1. **Demo rápida** da prova de conceito rodando um ou dois cenários. O tutor escolhe uma regra do modelo e você mostra onde ela está no código.
2. **Uma mudança de regra inédita**, trazida pelo tutor. Antes de abrir o código, você responde: *o que muda no modelo? Em quais camadas?*
3. Conforme o caso, uma pequena alteração ao vivo, às vezes sem IA.

Se você entende o seu modelo, a defesa é tranquila. Ela existe para isso.

---

## Ficha de entrega

O modelo está em [`entregas/_modelo.md`](entregas/_modelo.md). Copie, renomeie com o seu usuário do GitHub e preencha.

---

Dúvidas? Abra uma issue. O tutor dá pistas, não respostas.
