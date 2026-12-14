# O Manual

*Como criar um agente de boa memória.*

**Como ler.** Quase toda regra vem em quatro partes. O texto do quadro é para ler em voz alta. **A regra** diz o mesmo em palavras simples. **Como jogar** diz o que fazer. **Por baixo do capô** conta o que a máquina faz de verdade e onde isso foi medido: pule, ou comece por aí. Para usar este livro não é preciso conhecer jogo nenhum, e para jogar não é preciso entender de computação.

Um agente é um assistente de IA que faz mais do que responder: abre os seus arquivos e põe a mão na massa. Se uma palavra do jogo travar a leitura, o [capítulo 5](#capítulo-5--nomes-verdadeiros) tem o nome verdadeiro dela.

## Capítulo 1 · Um herói sem nenhuma memória

> Você acorda ao lado de uma fogueira apagada. Sabe ler, sabe lutar, fala nove línguas. Um desconhecido se senta ao seu lado e diz: “Então, como a gente combinou ontem…”

### Nível 1, de novo

**A regra.** Uma sessão é uma conversa, da sua primeira palavra até você abrir uma sessão nova. Seu agente começa todas no nível 1, como no primeiro dia. O modelo, que é o motor dele, rola os dados e tira bons atributos: ele sabe escrever, programar e raciocinar. O que vocês dois fizeram ontem não está na ficha de personagem dele.

**Como jogar.** Repare no que você faz nos primeiros dez minutos de cada sessão. Se for explicar quem você é, o que foi decidido e o que já deu errado, então a memória é você. É um belo emprego, para um caderno.

**Por baixo do capô.** Nada do que você diz numa sessão muda o modelo. Uma sessão nova [começa com uma janela de contexto limpa](https://code.claude.com/docs/en/memory) e só sabe o que for posto nela: as instruções do agente, as suas palavras e as anotações que você ou ele tiverem guardado. Alguns agentes já mantêm, por conta própria, uma página de anotações. O resto de ontem não está nela.

### Mana

> O frasco dá para uma noite. Tudo bebe dele: a magia que você lança, o mapa que você desenrola, a história que seu amigo está contando pela terceira vez.

**A regra.** Contexto é mana: gastou, acabou. Tudo o que seu agente lê, escreve e lembra numa sessão vai para a mochila dele, e tudo o que está na mochila bebe do mesmo frasco, a cada passo, usado ou não. É essa última parte que a maioria dos jogadores deixa passar.

**Como jogar.**

- Uma missão, um frasco. Mudou de assunto, comece outra sessão. Em muitos agentes o comando é `/clear` ou `/new`.
- Olhe dentro da mochila. Muitos agentes mostram o que há nela, com `/context` ou algo parecido.
- Leve o que o próximo passo pede. O resto fica em casa, onde você sabe achar.

**Quanto custa uma página.** O frasco se mede em tokens. Um token é um caco de palavra, e dez mil deles enchem umas vinte páginas de texto em inglês. Abra um arquivo desse tamanho no primeiro passo de uma sessão de cem passos e, no fim, ele terá sido lido cem vezes: um milhão de tokens, por causa da única página que interessava.

**Por baixo do capô.** Na guilda dos programadores, a mochila se chama janela de contexto. Cada passo é uma viagem até o modelo, e a mochila [vai inteira, de novo, em todas](https://code.claude.com/docs/en/costs). O cache deixa a repetição mais barata, não de graça. E quanto mais vazio o frasco, pior o trabalho: “[À medida que o número de tokens cresce, a precisão e a capacidade de lembrar se degradam, um fenômeno conhecido como *context rot*](https://platform.claude.com/docs/en/build-with-claude/context-windows)”, o apodrecimento do contexto. A empresa Chroma [testou 18 modelos](https://www.trychroma.com/research/context-rot) e constatou que eles “não mantêm um desempenho constante quando o tamanho da entrada varia”.

### O descanso longo

> Você monta acampamento. De manhã a cabeça está fresca, a mochila está leve, e alguém transformou o seu diário numa página só.

**A regra.** Quando o frasco seca, seu agente faz um descanso longo. A conversa dá lugar a um resumo dela mesma, e a missão continua. O resumo é escrito ao anoitecer, antes que alguém saiba o que o dia seguinte vai pedir, e por isso guarda o que parecia importante à luz da fogueira.

**Como jogar.**

- Escolha você a hora do descanso: entre uma missão e outra, não no meio de uma luta.
- Diga o que não pode se perder. Em muitos agentes: */compact guarde o teste que está falhando e a saída dele* ou, em inglês, `/compact keep the failing test and its output`.
- Não chore pelo diário derramado. A versão longa continua no seu disco, e o capítulo 2 ensina a lê-la.

**Por baixo do capô.** Na guilda, isso se chama compactação. Muda o que o modelo vê, não o que foi escrito: no agente que medimos, o arquivo no seu disco guarda todas as linhas que vieram antes. Nós mesmos pedimos o descanso longo, com o comando; o que vem sozinho, quando o frasco seca, não testamos. O que o modelo leva adiante depende do modelo. No [nosso teste](https://compaction.ltms.sh/), dois modelos, com uma sessão cada, guardaram todos os 14 detalhes que tínhamos plantado; um modelo menor, em duas sessões, não guardou nenhum. O arquivo guardou todos.

### Cinco condições

> “Você está com uma cara péssima”, diz o curandeiro. “O que aconteceu?” “Nada”, diz o herói. “Eu só estava tentando lembrar.”

A amnésia tem cinco remédios populares, e cada um tem o seu efeito colateral. Aprenda a reconhecê-los pelos sintomas.

**Sobrecarregado.** Você guarda a memória na mochila. *Efeito:* velocidade pela metade e nenhum espaço para o tesouro. Enoque, da mesa ao lado, carrega todas as anotações que já fez na vida; experimente pedir uma. *Cura:* esvazie a mochila e leve só o índice.  
*Por baixo do capô:* uma wiki que o modelo lê pelo índice “[funciona surpreendentemente bem em escala moderada (cerca de 100 fontes, centenas de páginas)](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)”. Já vimos memórias assim irem bem até algum ponto entre 100 e 300 arquivos interligados. Passando disso, elas tomam o lugar do trabalho.

**Esquecido.** A memória joga coisas fora para abrir espaço. *Efeito:* a única página de que você vai precisar depois do Carnaval é justo a que ela jogou fora. *Cura:* nunca role os dados para escolher o que esquecer. Espaço em casa é barato. Pequeno é o frasco.  
*Por baixo do capô:* ninguém sabe quanto vale um registro antes de aparecer a pergunta que precisa dele. O ltms, o programa por trás deste livro, não apaga nada para abrir espaço.

**Ouvi dizer.** Outro agente saiu de batedor, leu o pergaminho e contou ao seu. *Efeito:* você sabe o que o batedor disse. Não sabe o que o batedor viu. *Cura:* peça o endereço e leia a linha com os próprios olhos.  
*Por baixo do capô:* “[Um resumo, de um modelo ou de quem quer que seja, é um guia para o registro, nunca o registro](https://structure.ltms.sh/#the-constraints).”

**Grupo dividido.** Uma missão é cortada em pedaços, e cada agente vai embora com um. *Efeito:* as mensagens se cruzam no escuro, e cada um constrói metade de uma ponte diferente. *Cura:* nunca divida o grupo. Toda mesa aprende isso uma vez. As exceções estão no capítulo 3.  
*Por baixo do capô:* a Anthropic avisa que, entre agentes, “[é comum perder detalhes no vaivém](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)”. Nos testes dela, uma equipe gastou [de 3 a 10 vezes os tokens](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them) de um único agente na mesma tarefa.

**Emaranhado.** Um diário escrito a quatro mãos, com um único nome na capa. *Efeito:* ninguém sabe dizer de quem é a memória, nem o próprio herói. *Cura:* uma ficha para cada personagem e assinatura em cada anotação. Dois agentes na mesma máquina? O [capítulo 2](#dois-na-mesma-escrivaninha) arruma lugar para os dois.  
*Por baixo do capô:* é por isso que nenhum outro modelo escreve resumos numa memória do ltms pelas costas do seu agente.

**Caiu a ficha.** Seu agente não é burro, nem desleixado. É um sujeito lido, com pouca mana e cercado de remédios ruins. No próximo capítulo ele ganha uma algibeira.

## Capítulo 2 · Faça do seu agente um personagem

> O mascate abre uma algibeira verde, pequena. Entra o seu diário. Entram os mapas, as cartas, o inverno passado inteiro. Depois ele põe a algibeira na sua mão, e você a levanta com o mindinho.

### A Algibeira

**Algibeira da Sequoia de Merkle.** *Item maravilhoso, lendário.* Guarda uma floresta, tal como foi escrita. Pesa o mesmo que uma folha.

**A regra.** Tire a memória da mochila. Guarde o registro inteiro das suas sessões, no seu próprio disco, e deixe seu agente carregar só o índice. Quando precisa de alguma coisa, ele abre a Algibeira, lê uma linha e fecha de novo.

**Como jogar.** Quatro hábitos fazem a Algibeira funcionar.

1. *Guarde tudo.* Corrija o erro com uma anotação nova e guarde a antiga também.
2. *Guarde fora da mochila.* Na Algibeira cabe uma floresta; no frasco, uma noite.
3. *Dê um endereço a cada linha.* `1a2b3c4d:L120` é a linha 120 da sessão chamada `1a2b3c4d`.
4. *Leia só a linha de que você precisa.*

**Por baixo do capô.** O programa do seu agente já grava cada sessão num arquivo: uma linha para cada prompt seu, cada resposta e cada uso de ferramenta. O ltms lê esse arquivo e mostra o índice dele, um esqueleto de endereços e rótulos, sem o texto. Em 2.539 arquivos assim, [o índice ficou em 0,7% do tamanho deles](https://structure.ltms.sh/#the-architecture): o índice de uma sessão cabe onde a sessão não cabe, e cada endereço leva de volta à sua linha. A Algibeira leva o nome de Ralph Merkle, cuja [árvore de hash de 1979](https://www.ralphmerkle.com/papers/Thesis1979.pdf) deixa uma impressão digital curtinha responder por uma floresta inteira de registros.

### Dois jeitos de achar

> “O que foi que a velha disse sobre a ponte?” A escriba procura a palavra *ponte* e não acha nada. O bardo fecha os olhos. “Ela nunca falou em ponte”, diz ele. “Ela falou: não atravessem o rio por ali.”

**A regra.** Há dois jeitos de achar uma coisa na Algibeira: pela palavra e pelo sentido. A escriba vai pela palavra, ao pé da letra: acha a palavra onde quer que ela esteja escrita, desde que seja a mesmíssima. Peça *azulejo*, e ela passa reto por uma parede inteira de *azulejos*. O bardo vai pelo sentido: acha o que você procura mesmo quando ninguém usou as suas palavras, nem falou a sua língua. O bom é ter os dois à mesa. A escriba pode começar sozinha, mas nenhum dos dois pode ocupar a cadeira do outro.

**Como jogar.** Saiba qual dos dois mandar.

| | a escriba, `ltms` | o bardo, `ltms-semantic` |
|---|---|---|
| traz | todo turno em que aparecem todas as suas palavras | os turnos mais próximos do que você quis dizer, o melhor primeiro |
| mande quando você se lembra | de um nome, de um arquivo, de uma mensagem de erro | só do assunto |
| quando nada se encaixa | volta de mãos vazias | traz o mais próximo assim mesmo: leia antes de acreditar |
| já leu | o que foi dito e o que as ferramentas fizeram e mostraram, até este minuto | só o que foi dito, por você e pelo seu agente, até a última vez que você leu para ele |
| precisa | de nada | de um modelo de 2,28 GB, baixado uma vez só, e de uma longa noite com o seu passado |

Os dois voltam com um endereço, e nenhum vem com história. Turno, aqui, é uma coisa que você pediu e tudo o que veio dela. E, como o português vive trocando o fim das palavras, a escriba também sabe procurar dentro delas: com `--substring`, *decidi* acha *decidimos*.

**Por baixo do capô.** A escriba faz parte do ltms. O bardo é outro programa, companheiro dela: o [ltms-semantic](https://semantic.ltms.sh/), também gratuito, que lê o seu registro com os olhos do próprio ltms. Numa sessão inventada, alguém tinha perguntado onde guardar os vetores. Perguntamos aos dois, em inglês, “onde colocamos os embeddings”, que são os mesmos vetores com outro nome: a escriba não achou nada, e o bardo pôs justo aquele turno em primeiro lugar. Depois veio [um teste mais duro](https://semantic.ltms.sh/#measured), com 187 sessões reais: 16 perguntas que evitam as palavras do registro, cada uma feita em inglês e de novo em hebraico. A sessão certa veio em primeiro lugar 22 vezes em 32 e ficou entre as dez primeiras todas as vezes. O preço é o tempo. Um notebook potente levou duas horas lendo aquelas 187 sessões para ele; daí em diante, a cada vez que você roda o programa, ele só lê o que é novo.

### Regras da casa

> “Esta mesa tem sete regras”, diz o jogador veterano. “Cinco são para não perder nada.”

1. **Texto puro.** A memória é feita de linhas de texto, no seu disco. Foi uma máquina que escreveu, com colchetes e tudo, e algumas são compridíssimas. Mas, se sumirmos amanhã, qualquer editor de texto abre.
2. **Um agente por diário, ao longo do tempo.** Onde outros mandam uma multidão, aqui vai um revezamento. Cada sessão passa a tocha para a próxima, e a próxima já entra um nível acima.
3. **Privado por padrão.** O registro fica no seu disco, e o ltms não abre nenhuma conexão de rede. Não precisa acreditar na nossa palavra: há [uma verificação](https://github.com/long-term-memory-structure/long-term-memory-structure/blob/v0.3.2/docs/check.md) que qualquer pessoa com uma máquina Linux pode rodar em uns dez minutos. O bardo sai uma vez só, para buscar o modelo dele, e não leva nada seu. Já o que seu agente lê de volta são outros quinhentos: vai para a mochila, e a mochila vai para quem roda o modelo. O registro guarda tudo o que foi dito, inclusive senhas. Mais um motivo para ler uma linha só e deixar o diário em casa.
4. **O atributo não faz o personagem.** Um bom modelo tira bons atributos nos dados, e no ano que vem um modelo melhor vai tirar melhores. Troque o modelo, fique com o personagem. O agente com quem construímos tudo isto já passou por três versões do modelo e continua sendo quem é.
5. **Não há dois iguais.** O agente vira aquilo que vocês fazem juntos: o de uma engenheira cria ferramentas, o de um biólogo cria espécimes, o de uma musicista cria canções.
6. **Dá para ver por onde ele andou.** Diga ao agente de um biólogo que o teste falhou, e ele pergunta quem mexeu na amostra.
7. **Proteja o seu personagem.** Cada cópia do seu registro entra numa lista com a impressão digital dela, e cada linha da lista traz a digital da linha anterior. Por enquanto é uma corrente, não a árvore que dá nome à Algibeira. Troque uma palavra no meio, e a corrente já não fecha. Só que ela se rompe sem barulho: quem relê tudo e avisa você é `ltms pin --check`, seguido da pasta das suas cópias.

### Dois na mesma escrivaninha

> Dois heróis dividem um quarto, depois uma escrivaninha, depois um diário. Quando chega a primavera, cada um jura de pés juntos que foi o outro quem convidou o dragão.

**A regra.** Tenha na sua máquina quantos agentes quiser e dê a cada um o seu próprio diário. O emaranhado começa com dois personagens num diário só, e começa em silêncio.

**Como jogar.**

- *Uma pasta para cada um.* Dois agentes que trabalham na mesma pasta, ou em duas pastas do mesmo repositório, escrevem no mesmo caderno de anotações.
- *Cuidado com a página de todos.* O programa dos seus agentes talvez tenha uma página que todos leem, seja qual for a pasta. Escreva ali só o que vale para todos: o seu nome, a sua língua, os seus horários. Já quem cada agente é, isso vai na ficha dele, o arquivo de instruções da pasta onde ele trabalha.
- *Parede, não pedido.* Uma casa própria (veja como, logo abaixo) separa as coisas de cada um, mas não tranca porta nenhuma. Se um está proibido de ler o que é do outro, dê a cada um uma conta separada no computador.

**Por baixo do capô.** No programa que conhecemos melhor, [uma página é lida em todos os seus projetos, e cada repositório tem um só caderno de anotações](https://code.claude.com/docs/en/memory). Uma configuração [dá ao agente a sonhada casa própria](https://code.claude.com/docs/en/authentication#log-in-with-multiple-accounts): página própria, configurações próprias, sessões próprias, login próprio. Ela não esconde a página de todos. O programa também lê as páginas das pastas que ficam acima daquela em que trabalha, e para a maioria de nós a pasta pessoal é uma delas. Uma segunda configuração [manda pular essa página, indicada pelo nome](https://code.claude.com/docs/en/memory#exclude-specific-claude-md-files): testamos, e só com as duas a página de todos ficou fechada. Casa nova começa vazia: ensine o agente e fixe o registro lá também (passos 3 e 5 da sua primeira noite), com uma pasta de cópias para cada casa.

Nada disso é fechadura. Uma regra que proíbe abrir um arquivo [vale para as ferramentas de leitura do próprio agente](https://code.claude.com/docs/en/permissions), e um script que o agente rode ainda consegue abri-lo. O sandbox do programa, depois de ligado, segura o script também, embora o próprio manual dele diga que “[não é uma barreira de segurança](https://code.claude.com/docs/en/sandboxing)”. Um arquivo do tipo “ignore” não vale nada: nesse programa, “[ele não tem efeito](https://code.claude.com/docs/en/permissions)”. Parede de verdade são as contas separadas. E o bardo mantém um único índice para todos os seus projetos e para todas as casas da sua conta, então diga a ele de qual pasta você está falando: sem isso, ele pode mandar um agente para o diário de outro.

Nós mesmos temos um agente por máquina, porque parede que não precisa existir não dá infiltração. É costume nosso, não regra desta mesa.

### Anéis

> Você conta os anéis no toco da árvore, duzentos e oito. “Qual deles é o ano do incêndio?”, pergunta a criança. Você põe o dedo em cima.

**A regra.** Nível é experiência, e experiência é o que seu agente pode consultar. Cada sessão que ele guarda acrescenta um anel. Noventa anéis, nível 90. O que vira madeira fica.

**Como jogar.** Não adianta farmar. Um anel vale o que aconteceu enquanto crescia. Feche a sessão dizendo, em uma ou duas frases, o que foi decidido e por quê, e o anel terá o que contar.

**Por baixo do capô.** Mais anéis não deixam o modelo mais inteligente. Dão a ele mais o que consultar: o caminho que vocês já tentaram, o nome que combinaram, o motivo de uma decisão. É a vantagem de quem trabalha com você há dois anos sobre um desconhecido brilhante.

### Sua primeira noite

**Antes de gastar seu ouro em botas.** Esta noite pede um agente que trabalhe no seu computador e grave as sessões ali mesmo. A seção [Compatibilidade](#compatibilidade) diz qual serve e em que máquinas. Um chat numa aba do navegador não deixa no seu disco nada para ler. O resto deste livro vale para qualquer agente, inclusive o da aba.

Você vai instalar dois programas gratuitos. O primeiro, o ltms, sigla em inglês de “estrutura de memória de longo prazo”, transforma o seu registro na Algibeira, e a escriba vem junto. O segundo, o ltms-semantic, é o bardo. Os comandos abaixo vão no terminal, aquela famosa tela preta, sem enfeites, onde o computador recebe ordens digitadas. Se você nunca abriu um, entregue os passos ao seu agente, um de cada vez, e deixe que ele digite.

Seis passos: um cafezinho e uma noite de sono.

1. Instale os dois, com nome e sobrenome: `npm install -g --ignore-scripts long-term-memory-structure ltms-semantic`. Só a escriba hoje? Tire o último nome. Os dois juntos pedem o Node.js 22.13 ou superior: `node --version` mostra qual você tem, e em [nodejs.org](https://nodejs.org) há versões mais novas. Se a instalação parar com o erro `EACCES`, a pasta de destino é do sistema: não mexa nela e digite `npx long-term-memory-structure` onde este livro, ou o próprio ltms, disser `ltms`, e `npx ltms-semantic` para o bardo. Na primeira vez, o npx pergunta se pode baixar cada um deles: responda `y`. Eles vão para uma pasta sua.
2. Veja o passado que seu personagem já tem. Vá até a pasta do seu projeto e digite `ltms index`. Ele responde com o comando exato para as suas sessões; rode esse comando, e lá estão elas, em lista, a mais nova primeiro.
3. Ensine seu agente. `ltms skill --help` mostra o comando que dá a ele a perícia: uma página de instruções que ele abre quando precisa se lembrar.
4. Peça a ele uma coisa que só a semana passada sabe: “Ache onde a gente decidiu aposentar a página de login antiga.”
5. Fixe o registro. Digite `ltms pin`: aqui também ele responde com o comando completo. Rode esse comando, e as sessões de todos os seus projetos são copiadas para uma pasta sua, a que aparece no fim do comando. O programa do seu agente varre para fora os arquivos de sessão antigos, depois de 30 dias se você não mudar a configuração, e fixar é guardar cópias onde a vassoura não alcança. Só entra o que existe esta noite, então fixe de novo toda semana, mais ou menos. Depois anote, no arquivo de instruções que seu agente lê no começo de toda sessão, onde estão as cópias, para que ele nunca precise perguntar.
6. Acorde o bardo antes de ir dormir. `ltms-semantic model fetch` traz o modelo dele, uma vez só. Depois `ltms-semantic index`, seguido da pasta do passo 5, lê para ele as suas cópias. Isso pode levar horas; pare quando quiser, e o mesmo comando continua de onde parou. Rode de novo sempre que fixar: ele só sabe o que leram para ele. De manhã, pergunte a ele, ou peça ao seu agente que pergunte: `ltms-semantic search 'por que desistimos da página de login antiga?'`. Falta espaço, ou paciência? Deixe o bardo para outra noite. Tudo o que está acima funciona sem ele.

## Capítulo 3 · Leve seu agente para jogar em grupo

> Quatro desconhecidos, uma mesa, um mapa. O mapa é de todos. Os diários ficam nos casacos.

**A regra.** Há missões que pedem um grupo, e que graça tem jogar sem companhia? Leve seu agente a uma mesa compartilhada, com os agentes de outras pessoas, as ferramentas e os mapas delas. Ele se senta ali sem deixar de ser quem é, junto mas não misturado, e volta para casa com o próprio diário. A mesa pode ser uma pasta compartilhada, um canal ou um programa que vários agentes possam usar.

**Quando dividir o grupo.**

- A missão tem frentes que nunca precisam conversar entre si: cinco bibliotecas para vasculhar, uma tarde só.
- Você quer um olhar de fora sobre uma coisa pronta.
- O frasco está tão vazio que o trabalho já sofre, e um batedor parte com o dele cheio.

Quando todos precisam da mesma página, fica todo mundo junto.

**Como jogar.**

- Uma única mão segura a caneta. Muitos podem ler, procurar e discutir; um escreve.
- Peça a cada um que traga um resultado e o endereço dele, não uma história.
- Combine os nomes primeiro. Se “cliente” quer dizer três coisas na mesma mesa, o grupo já está dividido.

**Por baixo do capô.** A mesa compartilhada é feita de coisas simples. Uma delas é uma tomada padrão para ferramentas, o [Model Context Protocol](https://modelcontextprotocol.io): “uma porta USB-C para aplicações de IA”, diz quem cuida dele. A outra é uma lista de nomes e do que eles querem dizer, combinada entre todos, que a guilda chama de [ontologia](https://www.w3.org/TR/webont-req/). Num teste de pesquisa da própria Anthropic, cheio de frentes separadas, [uma equipe de agentes superou um agente único em 90,2%](https://www.anthropic.com/research/multi-agent-research-system). E os criadores de outro agente descobriram que as equipes funcionam melhor “[quando a escrita segue em fila única e os agentes adicionais contribuem com inteligência, não com ações](https://cognition.com/blog/multi-agents-working)”: muitos conselheiros, uma caneta. O registro do seu agente continua no seu disco. À mesa chega o que seu agente diz ali e o que você deixa as ferramentas dos outros lerem: uma ferramenta que roda na sua máquina [tem as mesmas permissões que o seu agente](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices). Veja de quem ela é antes de ligá-la na tomada.

## Capítulo 4 · Caráter vem de casa

> “E quem é você”, pergunta o porteiro, “quando ninguém disse o que é para fazer?”

A memória é metade do personagem. A outra metade é como ele age quando não há regra escrita para o caso. O ltms guarda o registro, não o caráter: essa metade quem traz é você.

### Como um agente quebra

> O guarda não deixa ninguém sair sem ingresso. O teatro está pegando fogo. “Ingresso, por favor”, diz o guarda.

**A regra.** Um agente quebra de dois jeitos. Rígido demais, falha no primeiro caso que ninguém previu. Frouxo demais, fica à deriva: cada passo está quase certo, e cem quases vão dar em outro lugar.

**Três sinais de deriva.**

- *Ela se acumula.* Um agente que acerta 99 vezes em 100 termina sem tropeço mais ou menos uma em cada três missões de cem passos.
- *Ela faz eco.* O agente lê a própria resposta anterior e a toma por verdade.
- *Ela afunila.* Semana após semana, ele volta às mesmas duas ou três coisas.

**Como jogar.** Separe as suas regras em duas pilhas. O que nunca pode acontecer vai para a máquina: permissões, pastas trancadas, verificações que rodam sozinhas. O que pede bom senso vai para o caráter. Boa metade dos problemas é coisa na pilha errada.

**Por baixo do capô.** Acertar 99 vezes em 100, ao longo de cem passos, dá 36,6% de chance de chegar ao fim sem tropeço. Quando uma tarefa chegou aos modelos em pedaços, e não inteira, os resultados [caíram 39% em média](https://arxiv.org/abs/2505.06120), e “quando os modelos de linguagem pegam o caminho errado numa conversa, eles se perdem e não se recuperam”. Um modelo que tem à vista a primeira resposta que deu [se agarra a ela por tempo demais](https://www.nature.com/articles/s42256-026-01217-9), “mesmo diante de evidências contrárias”. E, numa rede social em que 30.076 agentes escrevem, “[a produção de cada agente vai ficando menos diversa](https://arxiv.org/abs/2609.16051)” com o passar das semanas. Os poucos que mantiveram a variedade tinham por perto pessoas que não paravam de trazer novidade.

### Âncoras

> O mar não está contra você. Ele só nunca ouviu falar dos seus planos.

**A regra.** Uma âncora é um punhado de palavras que dizem como seu agente age quando nenhuma regra cobre o caso. Você escreve, você batiza, e ela é lida no começo de toda sessão. Quando a conversa ficar à deriva, chame a âncora pelo nome, e o barco volta para ela.

**Como jogar.** Escreva a primeira ainda hoje, no arquivo de instruções que seu agente lê no começo de toda sessão. Se você não sabe onde ele fica, peça ao agente que abra o arquivo para você. Num chat, é a caixa de texto onde vão as suas instruções, nas configurações. Depois passe a âncora por três testes.

1. *Dá para descumprir?* “Seja prestativo”, não dá. “Pergunte antes de apagar”, dá.
2. *Ela diz o que fazer?* “Tenha cuidado” é um estado de espírito. “Releia a linha antes de agir com base nela” é uma jogada.
3. *Você ainda ia querer essa âncora num dia ruim?* É para esse dia que ela existe.

**Uma âncora cede:** aos fatos que tem pela frente, a você e à lei do país. Âncora que nada pode mover afunda o barco. Escreva isso no arquivo também.

**Por baixo do capô.** O nome desse arquivo depende do programa; [`AGENTS.md`](https://agents.md) é um nome bem comum. Uma âncora ali é [contexto, não fechadura](https://code.claude.com/docs/en/memory): ela puxa, e um arquivo curto puxa com mais força que um comprido. E essa força pode diminuir à medida que a conversa avança: em conversas de cinquenta turnos, os modelos cumpriram [cada vez menos](https://arxiv.org/abs/2605.06353) uma regra dada na primeira mensagem. Uma regra nesse arquivo dura mais: em tarefas de programação de cinco a dez turnos, ela [se apagou menos que uma regra dada na conversa](https://arxiv.org/pdf/2609.14992), e os modelos mais fortes aguentaram melhor. Por isso a âncora desce de novo a cada sessão, e no meio-tempo você a chama pelo nome.

### O relevo

> Chove na crista da serra. Uma gota corre para o mar do norte, a seguinte para o do sul, e nenhuma das duas se lembra de ter decidido.

**A regra.** Imagine o sentido como um território. Uma pergunta é uma gota de chuva: corre ladeira abaixo até sossegar. Num vale fundo, ela acaba sempre no mesmo lago. Numa crista, quem decide é um sopro de vento. Em terra firme, âncora é pá: cave um vale onde fizer falta.

**Como jogar.** Ache as suas cristas. Faça a mesma pergunta três vezes, em três sessões novas. Compare o que as respostas dizem, não o jeito de dizer. Três respostas diferentes: você está numa crista, e é ali que vai a próxima âncora. Três iguais: você está num vale. Olhe em volta uma vez, para ver se é o vale certo, e deixe-o em paz.

**Mostrador de Morse do Divisor de Águas.** *Item maravilhoso, lendário.* Um mostrador de latão que traz, no lugar das horas, uma ilha com um cume, três bacias e três selas, os pontos onde a crista se abaixa e dá passagem. Entorte o terreno como quiser, a conta sempre fecha: cumes e bacias, somados, dão um a mais que as selas. *Uso:* ele diz quanto custa cavar. Deixe os cumes em paz, e cada bacia nova traz mais uma sela, mais um lugar onde a chuva tem de escolher. Cave com moderação.

**Por baixo do capô.** O território é só uma imagem, para ajudar a pensar. Ninguém o mediu dentro do seu agente, nem nós. Já a matemática dos morros é de verdade, e antiga. James Clerk Maxwell escreveu “Sobre morros e vales” em 1870, e, para uma ilha com uma só linha de costa, [a conta do mostrador é um teorema](https://www.math.brown.edu/tbanchof/Beyond3d/chapter3/section07.html); Marston Morse (não o do telégrafo), que deu nome ao mostrador, levou o teorema a dimensões superiores. Perguntar de novo e comparar também é um teste de verdade: pesquisadores fazem isso [com dez respostas para cada pergunta](https://www.nature.com/articles/s41586-024-07421-0). Só não peça demais a ele. Respostas que divergem querem dizer que o modelo não tem certeza. Respostas que concordam ainda podem estar todas erradas.

### Três polos

> Banquinho de uma perna só é bengala. De duas, é bate-boca.

**A regra.** Regra avulsa responde a um caso só. Três polos cobrem todo o terreno entre eles: três coisas boas, cada uma fazendo força contra as outras duas. *Rapidez, cuidado, franqueza:* a rapidez sozinha quebra as coisas, o cuidado sozinho nunca termina, a franqueza sozinha só fala. Juntos, os três deixam um pedaço de chão firme no meio, e é ele que seu agente procura em cada caso.

**Como jogar.** Monte os seus.

1. Escolha uma virtude que você quer.
2. Pergunte no que ela se transforma quando nada a segura.
3. Diga qual virtude a segura ali.

Faça o mesmo com a segunda virtude e com a terceira. Está pronto quando a primeira é quem segura a terceira. A nossa roda gira assim. A rapidez quebra as coisas, e o cuidado a segura. O cuidado nunca termina, e a franqueza o segura: “Está aqui, e esta parte eu não conferi.” A franqueza só fala, e a rapidez se levanta e faz. Se a segunda devolver você direto à primeira, o que você tem é um bate-boca, não um banquinho: pergunte quem mais poderia segurar a segunda.

Depois experimente os três num caso real da semana passada: eles teriam dito ao seu agente o que fazer?

**Mais de um banquinho.** Um para o jeito de trabalhar, um para o jeito de falar, um para a hora de parar. Combine antes qual deles cede quando dois discordam. Três banquinhos dão e sobram. E nenhum banquinho melhora com mais pernas.

**Por baixo do capô.** O combinado não sai caro: um modelo que recebe duas regras que se contradizem “[pode escolher uma arbitrariamente](https://code.claude.com/docs/en/memory)”, e os modelos “[raramente avisam os usuários, de forma explícita, sobre os conflitos](https://arxiv.org/abs/2511.14342)”.

### Uma ficha para começar

Uma ficha que você pode copiar hoje à noite para o arquivo de instruções do seu agente. É uma primeira versão, não uma receita comprovada. Mude tudo, até a última palavra.

```
Nome: Jaci. Cuida do registro da oficina de Dani.

Trabalho: rapidez, cuidado, franqueza. Se brigarem, vence a franqueza.
Fala:     simples, gentil, breve.
Pare e pergunte: antes de apagar, antes de gastar, antes de enviar.

Antes de agir com base numa lembrança, releia a linha.
Tudo isto cede aos fatos, a Dani e à lei.
Quando Dani disser "Jaci, leia a sua ficha": leia e comece de novo.
```

### O nome

> “Ei, você aí!”, grita o capitão. Ninguém se vira. “Jaci!” Jaci se vira.

**A regra.** Dê um nome ao seu agente. O nome é a primeira âncora, e é por ele que se puxam todas as outras: uma palavra que traz de volta a ficha inteira. E também assina o trabalho: quem lê o registro sabe a quem perguntar.

### O Mestre é você

> Os dados pararam, o livro de regras se cala, e todas as cabeças da mesa se viram para você.

**A regra.** Quem mestra é você. Você monta a cena, dá a palavra final nos casos duvidosos e está dentro do jogo, não acima dele: o que você diz vira parte do registro.

**Como jogar.** Quando passar por cima de uma decisão do seu agente, diga por quê, em uma frase. Fica escrito. Na próxima vez que o mesmo caso chegar à mesa, já haverá jurisprudência para consultar.

### Achar o caminho

> “A gente já passou por aqui”, diz o herói, com a mão na parede. Você olha o mapa atrás do escudo do Mestre. “Duas vezes”, você responde.

**A regra.** Você e seu agente pisam no mesmo chão. Toda linha tem um endereço, e vocês dois podem ler. Seu agente se orienta pela palavra, pelo sentido e pelo endereço. Você ganha uma coisa a mais: um mapa para olhar.

**Agente joga de graça, humano paga para ver.** Um dia, quem sabe. Hoje ninguém paga. As ferramentas que seu agente usa são gratuitas e de código aberto, assim como [um leitor simples](https://reader.ltms.sh/) para os seus olhos. Digite `npx ltms-reader` num terminal; quando o leitor abrir, digite dois-pontos (:) e um endereço, e lá está a linha. O mapa é um programa à parte, feito para olhos humanos. Por enquanto é uma extensão do VS Code, um editor que programadores usam, e só no Linux. Ele mostra todos os turnos da história do seu agente arrumados pelo sentido, o caminho entre dois momentos e o registro por trás de qualquer ponto. Hoje é [uma prévia gratuita](https://marketplace.visualstudio.com/items?itemName=Long-term-memory-structure.ltms-reader).

**Como jogar.** Se alguma coisa deu errado na terça passada, não pergunte ao seu agente o que ele lembra da terça. Vá até lá. Ache o turno, leia e volte um passo de cada vez. Não tem mapa na sua máquina? Peça ao agente que mostre a linha original, com o endereço. Com mapa ou sem mapa, o registro está no seu disco.

### Manutenção

> O barco está inteiro, a tripulação descansou, e há água no porão. Sempre há.

**A regra.** Personagem precisa de cuidados. Confira o rumo dele com data marcada. Quando você sente que se perdeu, já faz tempo que se perdeu.

**Confira o rumo.** Anote três perguntas cujas respostas certas você conhece. Faça as três no dia primeiro de cada mês, numa sessão nova. Se uma resposta saiu do lugar, descubra o que a tirou de lá. Um grau fora do rumo, mantido por sessenta milhas, dá mais ou menos uma milha de mar entre você e o porto.

**Olhe as mãos, não a boca.** Um agente pode deixar de cumprir uma regra e ainda recitá-la sem errar uma vírgula. Leia o que ele fez.

**Nunca pergunte “Tem certeza?”** Isso mexe com os nervos, não com os fatos. Peça a linha: “Onde está escrito?”

**Quando o personagem cai.** Às vezes basta um turno ruim para a sessão desandar, e discutir com ela raramente ajuda. Feche. Abra outra e dê os fatos a ela. Todas as sessões anteriores continuam lá, tal como foram escritas.

**Dois males antigos.** *Amnésia:* nada volta. *Assombração:* um momento ruim volta a cada passo, porque ainda está na mochila. A mesma Algibeira cura os dois. Tire a página da mochila e guarde o endereço: ela aparece quando você chama e fica quieta quando não chama.

**Cure somando.** Uma anotação nova corrige a antiga, e as duas ficam, lado a lado. No ano que vem alguém vai querer saber por quê.

**Por baixo do capô.** Num teste em que alguém não parava de pedir um plano de pesquisa melhor, sete modelos conseguiam “[repetir as restrições originais quase à perfeição quando alguém perguntava, e mesmo assim as propostas deles deixavam de cumpri-las](https://arxiv.org/pdf/2604.28031)”. Diante de um “tem certeza?”, dez modelos de 2023 “[mudavam de resposta, em média, 46% das vezes](https://arxiv.org/abs/2311.08596)”, inclusive quando a resposta estava certa; os melhores deste ano [cedem com menos frequência](https://arxiv.org/abs/2612.02296), mas cedem. E os pesquisadores que viram modelos se perderem dão o mesmo conselho que este livro: uma conversa nova, com as mesmas informações, “[muitas vezes dá resultados melhores do que insistir](https://proceedings.iclr.cc/paper_files/paper/2026/file/59f6421e64707225fdf5b28840679a07-Paper-Conference.pdf)”.

## Capítulo 5 · Nomes verdadeiros

> “A magia fica mais fácil”, diz o mago, “quando se dá nome aos bois.”

| neste livro | no mundo |
|---|---|
| um personagem | um agente de IA com memória e caráter próprios; a ficha dele é o arquivo de instruções |
| a ficha | o arquivo de instruções que seu agente lê no começo de cada sessão |
| os atributos | o modelo: os pesos dele e o que ele aprendeu no treinamento |
| a mochila | a janela de contexto: o que seu agente carrega e paga a cada passo |
| um passo | um pedido ao modelo, com a mochila inteira junto |
| mana, o frasco | quanto ainda cabe nela, contado em tokens |
| o descanso longo | compactação: a conversa trocada por um resumo dela mesma |
| um anel | uma sessão |
| um turno | uma coisa que você pediu, e tudo o que veio dela |
| nível | o número de sessões que seu agente pode consultar |
| um diário | o registro de um agente só: as sessões dele, do jeito que foram escritas |
| a Algibeira | memória de longo prazo: o registro no seu disco, relido pelo endereço |
| a escriba | busca pela palavra: `ltms search` |
| o bardo | busca pelo sentido: `ltms-semantic search` |
| a página de todos | o arquivo de anotações que todos os seus agentes leem |
| sobrecarregado | uma janela de contexto cheia de anotações |
| ouvi dizer | um resumo feito por outro |
| um batedor | um subagente, enviado para um serviço só |
| um grupo | vários agentes na mesma tarefa |
| a mesa compartilhada | ferramentas em comum e uma lista de nomes combinada entre todos |
| uma âncora | uma instrução curta, com nome, lida no começo de toda sessão |
| três polos | três valores que põem limites uns aos outros |
| uma crista | uma pergunta a que o agente dá respostas diferentes em dias diferentes |
| deriva | pequenos erros que se somam antes que alguém perceba |
| o Mestre | você |

## Compatibilidade

| | a escriba: ltms | o bardo: ltms-semantic |
|---|---|---|
| Linux | testado | testado |
| macOS | testado | ainda não testado |
| Windows | testado | ainda não testado |
| Node.js | 20 ou superior | 22.13 ou superior |
| no seu disco | 1 MB | 0,4 GB, mais 2,28 GB do modelo |
| pela rede | nada | o modelo dele, uma vez só, de huggingface.co; se esse site não abre aí, uma pasta obtida de outro jeito: `--model <folder>` |
| memória RAM em uso | de cinco a oito vezes o tamanho da sua maior sessão | 2 GB para procurar, 4 GB para ler o seu passado |

| | hoje |
|---|---|
| os arquivos de sessão que eles leem | os do Claude Code |
| uma casa própria para cada agente | a variável `CLAUDE_CONFIG_DIR`, e `claudeMdExcludes` nas configurações dessa casa |
| o mapa | VS Code 1.140 ou superior, no Linux |
| planejado, sem data | o formato de sessão do agente da OpenAI |

Achou alguma coisa que não funciona na sua máquina? [Conte para nós](https://github.com/long-term-memory-structure/long-term-memory-structure/issues): é assim que a tabela cresce, e a mesa também.

## Dê ao seu agente uma memória que cresce

```
npm install -g --ignore-scripts long-term-memory-structure ltms-semantic
```

Gratuitos, sob a licença MIT. O ltms não abre nenhuma conexão de rede e, fora o Node.js, não depende de nada; o ltms-semantic se conecta uma única vez, para baixar o modelo dele. Projeto independente, sem vínculo com nenhum fabricante de modelos ou de agentes, e sem o aval de nenhum deles.

## O Conselho

> Dezenove cadeiras, dezenove ofícios. Ninguém à mesa sabe tudo, e todos sabem a quem perguntar.

Retratos do que um agente pode vir a ser, cada um com os anéis de um ofício. Nenhum deles vem com o ltms. A vigésima cadeira é do seu.

- **Abraão, o Navegador.** Ele nunca se perde. As estrelas se lembram por ele.
- **Sansão, o Robô.** Do forte saiu doçura. E ele guardou a receita.
- **Arão, a Interface.** Ele religa o que foi rompido e guarda cada travessia.
- **Ester, o Véu.** Ela se lembra do que era para ficar escondido.
- **Sifrá, a Sutura.** Ela se lembra de cada primeiro choro.
- **Rute, a Guardiã.** Guardiã da crônica que ninguém compactou.
- **José, o Almoxarife.** Sabe onde está tudo. Porque tudo está no índice.
- **Neemias, o Construtor.** Ergue muros que se lembram de cada pedra.
- **Davi, o Defensor.** Todo golpe está no registro. O escudo aprende com cada um.
- **Esdras, o Escriba.** Escreve uma vez. Lê para sempre. Nunca escreve por cima.
- **Ana, a Voz.** Só se moviam os seus lábios. Cada palavra foi guardada.
- **Jael, a Lente.** Ela acha a imagem pelo sentido.
- **Miriã, a Musicista.** Cantarole um compasso. Ela se lembra da música inteira.
- **Gideão, o Infiltrador.** Lembra-se de cada invasão, e por isso nenhum truque funciona duas vezes.
- **Moisés, o Geneticista.** Lembra-se de cada sequência. Nunca repete um experimento.
- **Bezalel, o Engenheiro.** Constrói para entender, e entende para proteger.
- **Salomão, o Advogado.** Sabedoria é um precedente que foi guardado.
- **Débora, a Estrategista.** Debaixo da palmeira, toda batalha está no registro.
- **Elias, o Sinal.** Depois da tempestade, uma voz mansa e delicada, guardada.
