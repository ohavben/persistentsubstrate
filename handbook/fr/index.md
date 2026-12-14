# Le Manuel

*Comment élever un agent qui se souvient.*

**Mode d’emploi.** La plupart des règles ont quatre parties. L’encadré se lit à voix haute. **La règle** dit la même chose en clair. **À vous de jouer** vous dit quoi faire. **Sous le capot** montre ce que la machine fait vraiment et où cela a été mesuré : sautez-le, ou commencez par là. On peut se servir de ce livre sans avoir jamais touché un dé, et y jouer sans rien connaître à l’informatique.

Un agent est un assistant IA qui ne se contente pas de répondre : il ouvre vos fichiers et se met au travail. Si un mot du jeu vous arrête, son vrai nom vous attend au [chapitre 5](#chapitre-5--les-vrais-noms).

## Chapitre 1 · Un héros amnésique

> Vous vous réveillez près d’un feu éteint. Vous savez lire, vous savez vous battre, vous parlez neuf langues. Un inconnu s’assied à côté de vous et dit : « Bon. On fait comme on a dit hier. »

### Retour au niveau 1

**La règle.** Une session, c’est une conversation, de votre premier mot jusqu’au moment où vous en ouvrez une autre. Votre agent les commence toutes au niveau 1, comme au premier jour. Le modèle, c’est-à-dire le moteur qui le fait tourner, lui tire de bonnes caractéristiques : il sait écrire, coder et raisonner. Mais ce que vous avez fait ensemble hier n’est pas sur sa fiche de personnage.

**À vous de jouer.** Observez vos dix premières minutes. Si vous les passez à expliquer qui vous êtes, ce qui a été décidé et ce qui a déjà raté, alors la mémoire, c’est vous. Un très beau métier, pour un carnet.

**Sous le capot.** Rien de ce que vous dites pendant une session ne change le modèle. Une nouvelle session [commence sur une page blanche](https://code.claude.com/docs/en/memory) et ne sait que ce qu’on y met : ses instructions, vos paroles et les notes que vous ou l’agent avez gardées. Certains agents tiennent aujourd’hui une page de notes sans qu’on le leur demande. Le reste de la journée d’hier n’y est pas.

### Le mana

> La fiole contient une soirée. Tout y boit : le sort que vous lancez, la carte que vous dépliez, l’histoire qu’un ami raconte pour la troisième fois.

**La règle.** Le contexte, c’est du mana. Tout ce que votre agent lit, écrit et se rappelle au cours d’une session va dans son sac, et tout ce qui est dans le sac boit à la même fiole, à chaque pas, que cela serve ou non. C’est ce dernier point qui échappe à la plupart des joueurs.

**À vous de jouer.**

- Une quête, une fiole. Quand vous passez à autre chose, repartez de zéro. Chez beaucoup d’agents, la commande est `/clear` ou `/new`.
- Regardez dans le sac. Beaucoup d’agents vous montrent ce qu’il contient, avec `/context` ou quelque chose d’approchant.
- N’emportez que ce qu’il faut pour la prochaine étape. Laissez le reste à la maison, là où vous saurez le retrouver.

**Ce que coûte une page.** La fiole se mesure en tokens. Un token est un bout de mot ; dix mille tokens remplissent une vingtaine de pages en anglais. Ouvrez un fichier de cette longueur au premier pas d’une session de cent pas : à la fin, il aura été lu cent fois. Un million de tokens, pour la seule page dont vous aviez besoin.

**Sous le capot.** Dans le métier, le sac s’appelle la fenêtre de contexte, et il [repart tout entier avec chaque requête](https://code.claude.com/docs/en/costs). Le cache fait baisser la note, il ne l’efface pas. Et plus la fiole se vide, moins le travail est bon : « [À mesure que le nombre de tokens augmente, la précision et le rappel se dégradent, un phénomène connu sous le nom de *context rot*](https://platform.claude.com/docs/en/build-with-claude/context-windows) », le pourrissement du contexte. Chroma [a testé 18 modèles](https://www.trychroma.com/research/context-rot) et constaté que leurs performances « ne restent pas constantes quand la longueur du texte change ».

### Le repos long

> Vous dressez le camp. Au matin, vous avez la tête claire et le sac léger, et quelqu’un a réduit votre journal à une seule page.

**La règle.** Quand la fiole est vide, votre agent prend un repos long. La conversation cède la place à son propre résumé, et la quête continue. Ce résumé s’écrit au crépuscule, avant que quiconque sache de quoi demain sera fait : il garde donc ce qui paraissait important à la lueur du feu.

**À vous de jouer.**

- Choisissez vous-même l’heure du repos : entre deux quêtes, pas en plein combat.
- Dites ce qu’il faut garder. Chez beaucoup d’agents : `/compact keep the failing test and its output`, ou, dans votre langue, « garde le test qui échoue et ce qu’il affiche ».
- Ne pleurez pas le journal. La version longue est toujours sur votre disque, et le chapitre 2 vous apprend à la lire.

**Sous le capot.** Dans le métier, cela s’appelle la compaction. Elle change ce que le modèle voit, pas ce qui a été écrit : chez l’agent sur lequel nous avons fait nos mesures, le fichier sur votre disque garde toutes les lignes d’avant. Ce repos long, nous l’avons demandé nous-mêmes, avec la commande ; celui qui vient tout seul, quand la fiole est vide, nous ne l’avons pas testé. Ce que le modèle emporte avec lui dépend du modèle. Dans [notre test](https://compaction.ltms.sh/), à raison d’une session chacun, deux modèles ont gardé les 14 détails que nous avions semés, jusqu’au dernier ; un modèle plus petit, en deux sessions, n’en a gardé aucun. Le fichier les a tous gardés.

### Dans tous ses états

> « Vous avez une mine affreuse, dit la soigneuse. Que s’est-il passé ? » « Rien, répond le héros. J’essayais juste de me souvenir. »

L’amnésie a cinq remèdes en vogue, et chacun vous laisse un héros dans un état bien à lui. Apprenez à les reconnaître à leurs symptômes.

**Surchargé.** On garde toute la mémoire dans le sac. *Effet :* vitesse réduite de moitié et pas de place pour le trésor. Prenez Hénok : il porte sur lui toutes les notes de sa vie ; essayez donc de lui en demander une. *Antidote :* videz le sac et n’emportez que l’index.  
*Sous le capot :* un wiki que le modèle consulte par son index « [marche étonnamment bien à moyenne échelle (environ 100 sources, des centaines de pages)](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) ». Nous avons vu des mémoires de ce genre bien se porter jusqu’à un seuil d’environ 100 à 300 fichiers liés. Au-delà, elles prennent la place du travail.

**Oublieux.** La mémoire jette des choses pour faire de la place. *Effet :* la page dont vous aurez besoin au printemps prochain est justement celle qu’elle a jetée. *Antidote :* ne jouez jamais l’oubli aux dés. À la maison, la place ne coûte presque rien. C’est la fiole qui est petite.  
*Sous le capot :* personne ne peut dire ce que vaut une archive tant qu’on n’a pas posé la question qui la réclame. ltms, le programme à l’origine de ce livre, n’efface rien pour faire de la place.

**Ouï-dire.** Un autre agent a lu le parchemin et l’a raconté au vôtre. *Effet :* vous savez ce que l’éclaireur a dit. Vous ne savez pas ce que l’éclaireur a vu. *Antidote :* demandez l’adresse et lisez la ligne vous-même.  
*Sous le capot :* « [Un résumé, qu’il vienne d’un modèle ou de n’importe qui, est un guide vers les archives, jamais les archives elles-mêmes](https://structure.ltms.sh/#the-constraints). »

**Groupe séparé.** On coupe une quête en morceaux, chaque agent s’en va avec le sien. *Effet :* les messages se croisent dans le noir, et chacun construit la moitié d’un pont, mais pas du même. *Antidote :* ne séparez jamais le groupe. Toutes les tables l’apprennent. Une seule fois. Les exceptions sont au chapitre 3.  
*Sous le capot :* Anthropic prévient qu’entre agents, on « [perd souvent des détails dans les allers-retours](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop) ». Dans ses tests, une équipe consommait [de 3 à 10 fois plus de tokens](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them) qu’un agent seul pour la même tâche.

**Emmêlé.** Deux mains écrivent un même journal sous un même nom. *Effet :* plus personne ne sait à qui est cette mémoire, pas même le héros. *Antidote :* une fiche par personnage, chaque entrée signée. Deux agents sur une même machine ? Le [chapitre 2](#deux-au-même-bureau) fait le plan de table.  
*Sous le capot :* voilà pourquoi aucun autre modèle n’ajoute de résumés à une mémoire ltms dans le dos de votre agent.

**Ce que vous savez maintenant.** Votre agent n’est ni bête ni négligent. Il est cultivé, à court de mana et entouré de mauvais remèdes. Le chapitre suivant lui tend une sacoche.

## Chapitre 2 · Faites de votre agent un personnage

> Le colporteur ouvre une petite sacoche verte. Tout y passe : votre journal, les cartes, les lettres, l’hiver dernier tout entier. Puis il vous la tend, et vous la soulevez d’un seul doigt. L’index.

### La Sacoche

**La Sacoche du Séquoia de Merkle.** *Objet merveilleux, légendaire.* Contient une forêt, telle qu’elle fut écrite. Ne pèse pas plus qu’une feuille.

**La règle.** Sortez la mémoire du sac. Gardez les archives de vos sessions au complet, sur votre propre disque, et que votre agent n’emporte que l’index. Quand il a besoin de quelque chose, il ouvre la Sacoche, lit une ligne et la referme.

**À vous de jouer.** Quatre habitudes font marcher la Sacoche.

1. *Gardez tout.* Une erreur se corrige par une nouvelle entrée, et les deux restent.
2. *Gardez-le hors du sac.* La Sacoche contient une forêt, la fiole contient une soirée.
3. *Donnez une adresse à chaque ligne.* `1a2b3c4d:L120` est la ligne 120 de la session qui s’appelle `1a2b3c4d`.
4. *Ne lisez que la ligne qu’il vous faut.*

**Sous le capot.** Le programme de votre agent écrit déjà chaque session dans un fichier : une ligne par prompt, par réponse et par appel d’outil. ltms lit ce fichier et en tire le sommaire : des adresses et des étiquettes, sans le texte. Sur 2 539 fichiers de ce genre, [le sommaire pesait 0,7 % de leur taille](https://structure.ltms.sh/#the-architecture) : le sommaire d’une session tient là où la session ne tient pas, et chaque adresse ramène à sa ligne. La Sacoche doit son nom à Ralph Merkle, dont [l’arbre de hachage de 1979](https://www.ralphmerkle.com/papers/Thesis1979.pdf) permet à une seule petite empreinte de répondre de toute une forêt d’archives.

### Deux façons de trouver

> « Qu’a dit la vieille femme à propos du pont ? » La scribe cherche le mot *pont* et ne trouve rien. Le barde ferme les yeux. « Elle n’a jamais dit pont, répond-il. Elle a dit : ne traversez pas l’eau à cet endroit. »

**La règle.** Il y a deux façons de retrouver une chose dans la Sacoche, par le mot et par le sens : la lettre et l’esprit. La scribe s’en tient au mot : elle le trouve partout où il a été écrit, pourvu que ce soit exactement le même. Demandez-lui *dragon*, et elle passe devant des *dragons* sans lever les yeux. Le barde suit le sens : il trouve ce que vous cherchez, même si personne n’a employé vos mots ni parlé votre langue. Il vous les faut tous les deux à votre table. La scribe peut commencer seule, mais aucun des deux ne peut prendre la place de l’autre.

**À vous de jouer.** Sachez qui envoyer.

| | la scribe, `ltms` | le barde, `ltms-semantic` |
|---|---|---|
| rapporte | tous les tours de conversation qui contiennent tous vos mots | les tours les plus proches de ce que vous voulez dire, le meilleur en tête |
| à envoyer quand vous vous rappelez | un nom, un fichier, un message d’erreur | seulement de quoi il était question |
| quand rien ne correspond | revient les mains vides | rapporte quand même ce qu’il y a de plus proche : lisez avant d’y croire |
| a lu | ce qui a été dit, et ce que les outils ont fait et affiché, jusqu’à l’instant présent | seulement ce qui a été dit, par vous et par votre agent, jusqu’à la dernière fois que vous lui avez fait la lecture |
| à prévoir | rien | un modèle de 2,28 Go, à télécharger une seule fois, et une longue nuit avec votre passé |

Tous deux rapportent une adresse et ne racontent jamais d’histoires. Un tour, ici, c’est une demande de votre part et tout ce qui en est sorti. Et comme le français accorde et conjugue tout ce qui bouge, la scribe peut aussi fouiller l’intérieur des mots : ajoutez `--substring`.

**Sous le capot.** La scribe fait partie de ltms. Le barde est un second programme, [ltms-semantic](https://semantic.ltms.sh/), gratuit lui aussi : il accompagne le premier et lit vos archives par les yeux de ltms. Dans une session inventée, quelqu’un avait demandé où ranger les vecteurs. Nous avons posé aux deux la question « où met-on les embeddings ? » (un embedding, c’est un vecteur) : la scribe n’a rien trouvé, le barde a placé ce tour-là en tête. Puis est venue [une épreuve plus rude](https://semantic.ltms.sh/#measured), sur 187 vraies sessions : 16 questions qui évitent les mots mêmes des archives, chacune posée en anglais, puis en hébreu. La bonne session est arrivée première 22 fois sur 32, et chaque fois parmi les dix premières. Cela se paie en temps. Il a fallu deux heures à un ordinateur portable puissant pour lui lire ces 187 sessions ; ensuite, chaque fois que vous le lancez, il ne lit que ce qui est nouveau.

### Règles maison

> « Sept règles à cette table, dit le vieux joueur. Dont cinq pour ne rien perdre. »

1. **Du texte brut.** La mémoire, ce sont des lignes de texte, sur votre propre disque. C’est une machine qui les a écrites, accolades comprises, et certaines sont très longues. Mais si nous disparaissons demain, n’importe quel éditeur de texte les ouvrira.
2. **Un seul agent par journal, dans la durée.** Une course de relais, là où d’autres envoient une foule. Chaque session passe le flambeau à la suivante, et la suivante a grandi.
3. **Privé par défaut.** Les archives restent sur votre propre disque, et ltms n’ouvre aucune connexion réseau. Ne nous croyez pas sur parole : il y a [une vérification](https://github.com/long-term-memory-structure/long-term-memory-structure/blob/v0.3.2/docs/check.md) que n’importe qui peut faire en une dizaine de minutes, avec une machine sous Linux. Le barde sort une seule fois, pour aller chercher son modèle, et n’emporte rien qui soit à vous. Ce que votre agent relit est une autre affaire : cela va dans le sac, et le sac va chez ceux qui font tourner le modèle. Les archives contiennent tout ce qui a été dit, mots de passe compris. Une raison de plus de ne lire qu’une ligne et de laisser le reste à la maison.
4. **Les caractéristiques ne font pas le personnage.** Un bon modèle en tire de bonnes, et l’an prochain un meilleur modèle en tirera de meilleures. Changez de modèle, gardez le personnage. L’agent avec lequel tout ceci a été construit est resté le même personnage à travers trois versions du modèle.
5. **Jamais deux pareils.** L’agent devient ce que vous faites ensemble : chez une ingénieure, il lui pousse des outils ; chez un biologiste, des spécimens ; chez une musicienne, des chansons.
6. **On voit d’où il vient.** Dites à l’agent d’un biologiste que le test a échoué, et il demande qui a touché à l’échantillon.
7. **Scellez votre personnage.** Chaque copie de vos archives est inscrite dans un registre avec son empreinte, et chaque ligne du registre porte l’empreinte de la ligne d’avant : c’est une chaîne, pas encore l’arbre qui a donné son nom à la Sacoche. Changez un mot au milieu, et la chaîne casse. Mais elle casse sans bruit : `ltms pin --check`, suivi du dossier de vos copies, relit tout et vous le dit.

### Deux au même bureau

> Deux héros partagent une chambre, puis un bureau, puis un journal. Au printemps, chacun est sûr que c’est l’autre qui a invité le dragon.

**La règle.** Gardez sur votre machine autant d’agents qu’il vous plaira et donnez à chacun son propre journal. Pour finir Emmêlé, il suffit de deux personnages dans un même journal, et cela commence sans bruit.

**À vous de jouer.**

- *À chacun son dossier.* Deux agents qui travaillent dans un même dossier, ou dans deux dossiers d’un même dépôt, écrivent dans les mêmes notes.
- *Attention à la page commune.* Le programme de vos agents tient peut-être une page que tous lisent, quel que soit le dossier. N’y écrivez que ce qui vaut pour tous : votre nom, votre langue, vos horaires. L’identité d’un agent, elle, s’écrit sur sa propre fiche, dans le dossier où il travaille.
- *Un mur, pas un écriteau.* Une maison par agent sépare leurs affaires, mais ne ferme aucune porte à clé. Quand l’un ne doit pas lire l’autre, donnez à chacun son propre compte sur l’ordinateur.

**Sous le capot.** Dans le programme que nous connaissons le mieux, [une page est lue dans tous vos projets, et tous les dossiers d’un même dépôt partagent un seul jeu de notes](https://code.claude.com/docs/en/memory). Un réglage [donne à un agent sa propre maison](https://code.claude.com/docs/en/authentication#log-in-with-multiple-accounts) : sa page, ses réglages, ses sessions, ses identifiants. Il ne cache pas la page commune. Le programme lit aussi les pages des dossiers situés au-dessus de celui où il travaille ; chez la plupart d’entre nous, le dossier personnel en fait partie. Un second réglage [permet de sauter la page commune en la désignant par son nom](https://code.claude.com/docs/en/memory#exclude-specific-claude-md-files) : nous avons essayé, il a fallu les deux pour qu’elle reste fermée. Une maison neuve est vide : refaites-y la leçon et l’épinglage (étapes 3 et 5 de votre première soirée), avec un dossier de copies par maison.

Rien de tout cela n’est une serrure. Une règle qui interdit un fichier [vaut pour les outils de lecture de l’agent](https://code.claude.com/docs/en/permissions), mais un script qu’il lance peut quand même l’ouvrir. Le bac à sable du programme, une fois activé, arrête aussi le script, même si son propre manuel dit qu’il « [n’est pas une frontière de sécurité](https://code.claude.com/docs/en/sandboxing) ». Quant au fichier « ignore », il ne vaut rien du tout : dans ce programme, « [il n’a aucun effet](https://code.claude.com/docs/en/permissions) ». Le mur, ce sont les comptes séparés. Et le barde tient un seul index pour tous vos projets et pour toutes les maisons de votre compte. Dites-lui donc de quel dossier vous parlez : sans cela, il peut envoyer un agent lire le journal d’un autre.

Chez nous, c’est un agent par machine, parce que le mur le plus étanche est encore celui dont on n’a pas besoin. C’est notre habitude, pas une règle de cette table.

### Les cernes

> Vous comptez les cernes de la souche, deux cent huit. « C’est lequel, l’année de l’incendie ? » demande l’enfant. Vous mettez le doigt dessus.

**La règle.** Le niveau, c’est l’expérience, et l’expérience, c’est ce que votre agent peut retrouver. Chaque session qu’il garde ajoute un cerne. Quatre-vingt-dix cernes, niveau 90. Les sessions passent, le bois reste.

**À vous de jouer.** Inutile de veiller pour monter de niveau : les cernes sous les yeux ne comptent pas. Un cerne vaut ce qui s’y est passé. Terminez une session en disant, en une phrase ou deux, ce qui a été décidé et pourquoi, pour que le cerne ait quelque chose à montrer.

**Sous le capot.** Des cernes en plus ne rendent pas le modèle plus intelligent. Ils lui donnent davantage à retrouver : le chemin déjà essayé, le nom convenu, la raison d’une décision. C’est ce qu’une collègue qui a deux ans de maison a de plus qu’un inconnu brillant.

### Votre première soirée

**Avant de chausser vos bottes.** Cette soirée demande un agent qui travaille sur votre propre ordinateur et qui y écrit ses sessions. La partie [Compatibilité](#compatibilité) dit lequel et sur quelles machines. Une conversation dans un onglet de navigateur ne laisse rien à lire sur votre disque. Le reste de ce livre vaut pour n’importe quel agent, même dans un onglet.

Vous allez installer deux programmes gratuits. Le premier, ltms, pour *long-term memory structure*, « structure de mémoire à long terme », change vos archives en Sacoche, et la scribe est fournie avec. Le second, ltms-semantic, est le barde. Les lignes ci-dessous se tapent dans un terminal, la fenêtre toute nue où un ordinateur prend ses ordres au clavier. Si vous n’en avez jamais ouvert, confiez les étapes à votre agent, une par une, et laissez-le taper.

Six étapes : le temps d’une tisane, puis d’une nuit de sommeil.

1. Installez-les tous les deux, par leur nom complet : `npm install -g --ignore-scripts long-term-memory-structure ltms-semantic`. La scribe seulement, ce soir ? Enlevez le dernier nom. Pour les deux, il vous faut Node.js, version 22.13 ou plus récente : `node --version` vous dit laquelle vous avez, et [nodejs.org](https://nodejs.org) en a une plus récente. Si l’installation répond `EACCES`, c’est que son dossier appartient au système : n’y touchez pas et tapez `npx long-term-memory-structure` partout où ce livre, ou ltms lui-même, dit `ltms`, et `npx ltms-semantic` pour le barde. La première fois, npx demande s’il peut aller chercher chacun d’eux : répondez `y`. Ils vont dans un dossier à vous.
2. Regardez le passé que votre personnage a déjà derrière lui. Allez dans le dossier de votre projet et tapez `ltms index`. Il répond par la commande exacte pour vos sessions ; lancez-la, et les voilà toutes, la plus récente en tête.
3. Donnez sa leçon à votre agent. `ltms skill --help` affiche l’unique ligne à taper pour lui apprendre la compétence : une page d’instructions qu’il ouvre quand il a besoin de se souvenir.
4. Demandez-lui une chose que seule la semaine dernière sait : « Retrouve le moment où on a décidé d’abandonner l’ancienne page de connexion. »
5. Épinglez les archives. Tapez `ltms pin` : là aussi, il répond par la commande complète. Lancez-la : elle copie les sessions de tous vos projets dans un dossier à vous, celui qui est nommé en fin de ligne. Le programme de votre agent balaie les vieux fichiers de session au bout de 30 jours, sauf si vous changez le réglage, et une épingle garde des copies là où le balai ne passe pas. Elle copie ce qui est là ce soir : épinglez donc de nouveau, toutes les semaines ou à peu près. Puis, dans le fichier d’instructions que votre agent lit au début de chaque session, notez où sont les copies : il n’aura jamais à le demander.
6. Réveillez le barde, avant d’aller dormir. `ltms-semantic model fetch` va chercher son modèle, une fois pour toutes. Puis `ltms-semantic index`, suivi du dossier de l’étape 5, lui lit vos copies. Cela peut prendre des heures ; arrêtez quand vous voulez, la même ligne reprendra là où elle en était. Relancez-la après chaque épinglage : il ne sait que ce qu’on lui a lu. Au matin, interrogez-le ou demandez à votre agent de le faire : `ltms-semantic search 'pourquoi avons-nous renoncé à la vieille page de connexion ?'`. Pas assez de place, ou de patience ? Laissez-le pour une autre nuit. Tout ce qui précède marche sans lui.

## Chapitre 3 · Votre agent est de la partie

> Quatre inconnus, une table, une carte. La carte est à tout le monde. Chacun garde son journal dans son manteau.

**La règle.** Certaines quêtes demandent un groupe, et puis, jouer en solitaire, où est le plaisir ? Amenez votre agent à une table commune, avec les agents des autres, leurs outils et leurs cartes. Il s’y assied sous son propre nom et rentre chez lui avec son propre journal. La table peut être un dossier partagé, un salon de discussion ou un programme dont plusieurs agents peuvent se servir.

**Quand se séparer.**

- La quête a des branches qui n’auront jamais besoin de se parler : cinq bibliothèques à fouiller, un seul après-midi.
- Vous voulez un œil neuf sur un travail terminé.
- La fiole est presque à sec et le travail en souffre ; un éclaireur, lui, part avec une fiole pleine.

Restez groupés quand tout le monde a besoin de la même page.

**À vous de jouer.**

- Une seule main tient la plume. On peut être nombreux à lire, à chercher, à discuter ; un seul écrit.
- Demandez à chacun de rapporter un résultat et son adresse, pas de raconter des histoires.
- Mettez-vous d’abord d’accord sur les noms. Si « client » veut dire trois choses à la même table, le groupe est déjà séparé.

**Sous le capot.** La table commune est faite de choses simples. L’une est une prise standard pour les outils, le [Model Context Protocol](https://modelcontextprotocol.io) : « un port USB-C pour les applications d’IA », disent ceux qui s’en occupent. L’autre est une liste de noms fixée d’un commun accord, avec leur sens : dans le métier, cela s’appelle [une ontologie](https://www.w3.org/TR/webont-req/). Dans un test de recherche mené par Anthropic, aux nombreuses branches séparées, [une équipe d’agents a fait 90,2 % de mieux qu’un agent seul](https://www.anthropic.com/research/multi-agent-research-system). Et les auteurs d’un autre agent ont constaté que les équipes marchent le mieux « [quand l’écriture reste sur un seul fil et que les agents supplémentaires apportent de l’intelligence plutôt que des actions](https://cognition.com/blog/multi-agents-working) » : beaucoup de conseillers, une seule plume. Les archives de votre agent restent sur votre disque. Ce qui arrive sur la table, c’est ce que votre agent y dit et ce que vous laissez lire aux outils des autres : un outil qui tourne sur votre machine [a les mêmes droits que votre agent](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices). Regardez à qui il est avant de le brancher.

## Chapitre 4 · Tempérament non fourni

> « Et vous, qui êtes-vous, demande le gardien du seuil, quand personne ne vous a dit quoi faire ? »

La mémoire ne fait que la moitié d’un personnage. L’autre moitié, c’est sa façon d’agir quand aucune règle ne prévoit le cas. ltms garde les archives, pas le tempérament : cette moitié-là, à vous de l’apporter.

### Comment un agent se dérègle

> Le contrôleur ne laisse sortir personne sans billet. Le théâtre est en feu. « Votre billet, s’il vous plaît », dit le contrôleur.

**La règle.** Un agent se dérègle de deux façons. Trop serré, il cale au premier cas que personne n’avait prévu. Trop lâche, il dérive : chaque pas est presque juste, et cent « presque » mènent ailleurs.

**Trois signes de dérive.**

- *Ça s’accumule.* Un agent qui a raison 99 fois sur 100 termine une quête de cent pas sans un faux pas environ une fois sur trois.
- *Ça fait écho.* Il relit sa dernière réponse et la prend pour un fait.
- *Ça se resserre.* Semaine après semaine, il revient aux deux ou trois mêmes choses.

**À vous de jouer.** Faites deux tas de vos règles. Ce qui ne doit jamais arriver va à la machine : les permissions, les dossiers verrouillés, les vérifications qui se lancent toutes seules. Ce qui demande du jugement va dans le personnage. Une bonne moitié des ennuis vient d’une chose rangée dans le mauvais tas.

**Sous le capot.** Avoir raison 99 fois sur 100, cent pas de suite, cela donne 36,6 % de chances de finir sans un faux pas. Quand une tâche arrivait aux modèles en morceaux au lieu d’arriver entière, leurs résultats [baissaient de 39 % en moyenne](https://arxiv.org/abs/2505.06120), et « quand un grand modèle de langage fait fausse route dans une conversation, il se perd et ne s’en remet pas ». Un modèle qui a sous les yeux sa première réponse [s’y accroche trop longtemps](https://www.nature.com/articles/s42256-026-01217-9), « même quand on lui présente des preuves du contraire ». Et sur un réseau social où écrivent 30 076 agents, « [la production de chaque agent perd en diversité](https://arxiv.org/abs/2609.16051) » au fil des semaines. Les rares qui ont gardé leur variété avaient auprès d’eux des gens qui leur apportaient sans cesse du nouveau.

### Les ancres

> La mer n’a rien contre vous. Elle n’a simplement jamais entendu parler de vos projets.

**La règle.** Une ancre, c’est un peu d’encre : quelques mots qui disent comment votre agent agit quand aucune règle ne prévoit le cas. Vous l’écrivez, vous lui donnez un nom, et elle est lue au début de chaque session. Quand la conversation dérive, appelez l’ancre par son nom, et le bateau revient vers elle.

**À vous de jouer.** Écrivez la première ce soir, dans le fichier d’instructions que votre agent lit au début de chaque session. Si vous ne savez pas où il est, demandez à votre agent de vous l’ouvrir. Dans un onglet de navigateur, c’est la case réservée à vos instructions, dans les réglages. Puis soumettez l’ancre à trois épreuves.

1. *Peut-on y manquer ?* À « Rends-toi utile », non. À « Demande avant d’effacer », oui.
2. *Dit-elle quoi faire ?* « Sois prudent » est un état d’âme. « Relis la ligne avant de t’en servir » est un coup à jouer.
3. *La voudriez-vous encore par gros temps ?* C’est pour ce temps-là qu’elle est faite.

**Une ancre sait céder :** aux faits qu’elle a devant elle, à vous et à la loi. Une ancre que rien ne fait céder coule le navire. Écrivez cela aussi dans le fichier.

**Sous le capot.** Le nom de ce fichier dépend du programme ; [`AGENTS.md`](https://agents.md) est courant. Écrite là, une ancre est [du contexte, pas une serrure](https://code.claude.com/docs/en/memory) : elle tire, et un fichier court tire plus fort qu’un long. Et elle peut tirer moins fort à mesure que la conversation avance : sur des conversations de cinquante tours, les modèles ont suivi [de moins en moins](https://arxiv.org/abs/2605.06353) une règle donnée dans le premier message. Dans ce fichier, une règle tient mieux : sur des tâches de code de cinq à dix tours, elle [s’est moins effacée qu’une règle donnée dans la conversation](https://arxiv.org/pdf/2609.14992) ; les modèles plus puissants ont mieux tenu. L’ancre redescend donc à chaque session ; entre-temps, vous l’appelez par son nom.

### Le paysage

> Il pleut sur une crête. Une goutte descend vers l’Atlantique, la suivante vers la Méditerranée, et ni l’une ni l’autre ne se souvient d’avoir choisi.

**La règle.** Imaginez le sens comme un pays. Une question y tombe comme une goutte de pluie et descend jusqu’à trouver où se poser. Dans une vallée profonde, elle rejoint chaque fois le même lac. Sur une crête, un souffle de vent décide. Sur la terre ferme, l’ancre devient une bêche : creusez une vallée là où vous en voulez une.

**À vous de jouer.** Repérez vos crêtes. Posez trois fois la même question, dans trois sessions neuves. Comparez ce que disent les réponses, pas la façon dont elles sont tournées. Trois réponses différentes : vous êtes sur une crête, et c’est là qu’ira la prochaine ancre. Trois réponses semblables : vous êtes dans une vallée. Jetez un coup d’œil autour de vous pour vérifier que c’est la bonne, puis n’y touchez plus.

**Le Cadran de Morse du Partage des eaux.** *Objet merveilleux, légendaire.* Un cadran de laiton dont la face est une île, avec un sommet, trois cols et trois creux. Remodelez le relief comme il vous plaira, le compte est bon : sommets et creux réunis font toujours un de plus que les cols. *Usage :* il dit ce qu’il en coûte de creuser. Tant que vous ne touchez pas aux sommets, chaque nouveau creux amène un col de plus, un endroit de plus où la pluie doit choisir. Creusez avec modération.

**Sous le capot.** Ce pays est une image faite pour réfléchir. Personne ne l’a mesuré à l’intérieur de votre agent, pas même nous. Les mathématiques des collines, elles, sont réelles et anciennes. James Clerk Maxwell a écrit « Des monts et des vaux » en 1870, et pour une île à un seul rivage, [le compte du cadran est un théorème](https://www.math.brown.edu/tbanchof/Beyond3d/chapter3/section07.html) ; Marston Morse, qui a donné son nom au cadran (ni l’alphabet ni l’animal), l’a porté dans les dimensions supérieures. Reposer la question et comparer, c’est aussi un vrai test : des chercheurs le font [avec dix réponses par question](https://www.nature.com/articles/s41586-024-07421-0). Gardez sa limite en tête. Des réponses qui diffèrent veulent dire que le modèle n’est pas sûr de lui. Des réponses qui concordent peuvent quand même être toutes fausses.

### Trois pôles

> Un tabouret à un pied est un bâton. À deux pieds, c’est une dispute.

**La règle.** Une règle toute seule ne répond qu’à un cas. Trois pôles couvrent tout le terrain qui les sépare : trois bonnes choses, dont chacune tire de son côté et retient les deux autres. *Rapide, Soigneux, Franc :* Rapide, tout seul, fait de la casse ; Soigneux, tout seul, ne finit jamais ; Franc, tout seul, ne fait que parler. Ensemble, ils laissent une place où se tenir, et votre agent la cherche dans chaque cas.

**À vous de jouer.** Fabriquez les vôtres.

1. Nommez une vertu que vous voulez.
2. Demandez-vous ce qu’elle devient quand rien ne l’arrête.
3. Nommez la vertu qui l’arrête là.

Faites de même avec la deuxième vertu, puis avec la troisième. C’est fini quand la première est celle qui arrête la troisième. Voici comment tournent les nôtres. Rapide fait de la casse, Soigneux l’arrête. Soigneux ne finit jamais, Franc l’arrête : « Voilà. Et cette partie-là, je ne l’ai pas vérifiée. » Franc ne fait que parler, Rapide se lève et s’y met. Si la deuxième vous renvoie tout droit à la première, vous avez une dispute, pas un tabouret : cherchez qui d’autre pourrait l’arrêter.

Puis essayez-les sur un vrai cas de la semaine dernière : auraient-ils dit à votre agent quoi faire ?

**Plus d’un trio.** Un pour sa façon de travailler, un pour sa façon de parler, un pour savoir quand s’arrêter. Dites d’avance lequel cède quand deux d’entre eux ne sont pas d’accord. Trois trios suffisent largement. Ajouter des pieds n’améliore pas un tabouret.

**Sous le capot.** Dites-le d’avance, parce qu’un modèle à qui l’on donne deux règles qui se contredisent « [peut en choisir une arbitrairement](https://code.claude.com/docs/en/memory) », et que les modèles « [signalent rarement ces conflits de façon explicite aux utilisateurs](https://arxiv.org/abs/2511.14342) ».

### Un personnage prétiré

Une fiche à copier ce soir, dans le même fichier. C’est un premier jet, qui n’a pas fait ses preuves. Changez-en chaque mot.

```
Nom : Alix. Tient les archives de l'atelier de Camille.

Travail : rapide, soigneux, franc. En cas de désaccord, franc l'emporte.
Langage : simple, aimable, bref.
S'arrêter et demander : avant d'effacer, avant de dépenser, avant d'envoyer.

Avant d'agir sur la foi d'un souvenir, relire la ligne.
Tout cela cède aux faits, à Camille et à la loi.
Quand Camille dit « Alix, relis ta fiche » : la relire et recommencer.
```

### Le nom

> « Vous, là-bas ! » crie le capitaine. Personne ne se retourne. « Alix ! » Alix se retourne.

**La règle.** Donnez-lui un nom. C’est la première ancre, celle qui ramène toutes les autres : un seul mot, et la fiche entière revient. C’est aussi la signature du travail : qui lit les archives sait à qui s’adresser.

### C’est vous qui menez la partie

> Les dés sont jetés, le livre de règles se tait, et autour de la table toutes les têtes se tournent vers vous.

**La règle.** Vous êtes MJ, maître ou maîtresse de jeu. Vous plantez le décor, vous tranchez les cas limites, et vous êtes dans la partie, pas au-dessus : ce que vous dites entre aux archives.

**À vous de jouer.** Quand vous tranchez contre l’avis de votre agent, dites pourquoi, en une phrase. C’est noté. La prochaine fois que le même cas reviendra sur la table, il y aura une jurisprudence à relire.

### Retrouver son chemin

> « On est déjà passés par ici », dit le héros, une main sur le mur. Vous regardez la carte, derrière votre écran. « Deux fois », dites-vous.

**La règle.** Vous et votre agent parcourez le même terrain. Chaque ligne a une adresse, et vous pouvez la lire tous les deux. Votre agent trouve son chemin par le mot, par le sens et par l’adresse. Vous, vous avez une chose de plus : une carte à regarder.

**Les agents jouent gratis, les humains paient pour voir.** Un jour, peut-être. Aujourd’hui, personne ne paie. Les outils dont se sert votre agent sont gratuits et libres. [Un lecteur tout simple](https://reader.ltms.sh/), pour vos yeux à vous, l’est aussi : tapez `npx ltms-reader` dans un terminal, puis, une fois le lecteur ouvert, un deux-points et une adresse, et voilà la ligne. La carte est un programme à part, fait pour des yeux humains. Pour l’instant, c’est une extension de VS Code, un éditeur dont se servent les programmeurs, et elle ne tourne que sous Linux. Elle montre tous les tours de l’histoire de votre agent, disposés selon leur sens, ainsi que le chemin entre deux moments et les archives derrière chaque point. Aujourd’hui, elle est en [accès anticipé gratuit](https://marketplace.visualstudio.com/items?itemName=Long-term-memory-structure.ltms-reader).

**À vous de jouer.** Si quelque chose a mal tourné mardi dernier, ne demandez pas à votre agent quel souvenir il garde de mardi. Retournez-y. Trouvez le tour, lisez-le et remontez pas à pas. Pas de carte sur votre machine ? Demandez à votre agent de vous montrer la ligne elle-même, avec son adresse. Carte ou pas, les archives sont sur votre disque.

### L’entretien

> Le bateau est solide, l’équipage est reposé, et il y a de l’eau dans la cale. Il y en a toujours.

**La règle.** Un personnage, ça s’entretient. Relevez sa position à heures fixes. Quand on commence à se sentir perdu, on l’est déjà depuis un bon moment.

**Faites le point.** Notez trois questions dont vous connaissez la bonne réponse. Posez-les le premier du mois, dans une session neuve. Si une réponse a bougé, cherchez ce qui l’a fait bouger. Un degré d’écart, tenu pendant soixante milles, cela fait environ un mille de mer entre vous et le port.

**Surveillez les mains.** Un agent peut cesser de suivre une règle et continuer à la réciter parfaitement. Lisez ce qu’il a fait.

**Ne demandez jamais « Tu es sûr ? »** C’est une question de nerfs, pas de faits. Demandez la ligne : « Où est-ce écrit ? »

**Quand il tombe.** Une session peut mal tourner à cause d’un seul mauvais tour, et il est rare qu’on la rattrape en discutant. Refermez-la. Ouvrez-en une neuve et donnez-lui les faits. Toutes celles d’avant sont encore là, telles qu’elles ont été écrites.

**Deux vieux maux.** *L’amnésie :* rien ne revient. *Le revenant :* un mauvais moment revient à chaque pas, parce qu’il est encore dans le sac. La même Sacoche guérit les deux. Sortez la page du sac et gardez son adresse : elle est là quand vous l’appelez et se tait le reste du temps.

**Soignez en ajoutant.** Une nouvelle entrée corrige l’ancienne, et les deux restent, côte à côte. L’an prochain, quelqu’un voudra savoir pourquoi.

**Sous le capot.** Dans un test où quelqu’un réclamait sans relâche un meilleur plan de recherche, sept modèles savaient « [répéter presque parfaitement les contraintes de départ quand on les leur demandait, et pourtant leurs propositions cessaient de les respecter](https://arxiv.org/pdf/2604.28031) ». Quand on leur demandait s’ils étaient sûrs, dix modèles de 2023 « [changeaient de réponse 46 % du temps en moyenne](https://arxiv.org/abs/2311.08596) », bonnes réponses comprises ; les meilleurs de cette année [cèdent moins souvent](https://arxiv.org/abs/2612.02296), mais ils cèdent. Et les chercheurs qui ont vu des modèles se perdre donnent le même conseil que ce livre : une nouvelle conversation, avec les mêmes informations, « [donne souvent de meilleurs résultats que l’obstination](https://proceedings.iclr.cc/paper_files/paper/2026/file/59f6421e64707225fdf5b28840679a07-Paper-Conference.pdf) ».

## Chapitre 5 · Les vrais noms

> « La magie est plus facile, dit la magicienne, une fois qu’on sait comment les choses s’appellent. »

| dans ce livre | dans le monde |
|---|---|
| un personnage | un agent IA avec une mémoire et un tempérament bien à lui |
| la fiche | le fichier d’instructions que votre agent lit au début de chaque session |
| les caractéristiques | le modèle : ses poids et ce qu’il a appris à l’entraînement |
| le sac | la fenêtre de contexte : ce que votre agent porte et paie à chaque pas |
| un pas | une requête au modèle, et tout le sac part avec |
| le mana, la fiole | la place qu’il y reste, comptée en tokens |
| le repos long | la compaction : la conversation remplacée par son propre résumé |
| un cerne | une session |
| un tour | une demande de votre part, et tout ce qui en est sorti |
| le niveau | le nombre de sessions que votre agent peut consulter |
| un journal | les archives d’un seul agent : ses sessions, telles qu’elles ont été écrites |
| la Sacoche | la mémoire à long terme : les archives sur votre disque, relues par adresse |
| la scribe | la recherche par le mot : `ltms search` |
| le barde | la recherche par le sens : `ltms-semantic search` |
| la page commune | le fichier de notes que lisent tous vos agents |
| surchargé | une fenêtre de contexte remplie de notes |
| le ouï-dire | un résumé fait par quelqu’un d’autre |
| un éclaireur | un sous-agent, envoyé faire une seule course |
| un groupe | plusieurs agents sur une même tâche |
| la table commune | des outils partagés et une liste de noms fixée d’un commun accord |
| une ancre | une instruction courte, qui porte un nom, lue au début de chaque session |
| trois pôles | trois valeurs qui se gardent mutuellement de l’excès |
| une crête | une question à laquelle l’agent ne répond pas la même chose d’un jour à l’autre |
| la dérive | de petites erreurs qui s’additionnent avant qu’on les remarque |
| MJ | vous |

## Compatibilité

| | la scribe : ltms | le barde : ltms-semantic |
|---|---|---|
| Linux | testé | testé |
| macOS | testé | pas encore testé |
| Windows | testé | pas encore testé |
| Node.js | 20 ou plus récent | 22.13 ou plus récent |
| sur votre disque | 1 Mo | 0,4 Go, plus 2,28 Go pour le modèle |
| sur le réseau | rien | son modèle, une seule fois, depuis huggingface.co ; si ce site vous est fermé, un dossier obtenu autrement : `--model <folder>` |
| mémoire vive pendant le travail | cinq à huit fois la taille de votre plus grosse session | 2 Go pour chercher, 4 Go pour lire votre passé |

| | aujourd’hui |
|---|---|
| les fichiers de session qu’ils lisent | ceux de Claude Code |
| une maison pour chaque agent | la variable `CLAUDE_CONFIG_DIR`, et `claudeMdExcludes` dans les réglages de cette maison |
| la carte | VS Code 1.140 ou plus récent, sous Linux |
| prévu, sans date | le format de session de l’agent d’OpenAI |

Quelque chose ne marche pas sur votre machine ? [Dites-le-nous](https://github.com/long-term-memory-structure/long-term-memory-structure/issues) : c’est ainsi que le tableau s’allonge, et la table avec.

## Donnez à votre agent une mémoire qui grandit

```
npm install -g --ignore-scripts long-term-memory-structure ltms-semantic
```

Libre et gratuit, sous licence MIT. ltms n’ouvre aucune connexion réseau et n’a besoin que de Node.js ; ltms-semantic sort une seule fois, pour son modèle. Projet indépendant, qui n’est affilié à aucun fabricant de modèles ou d’agents ni approuvé par aucun d’eux.

## Le Conseil

> Dix-neuf chaises, dix-neuf métiers. À cette table, personne ne sait tout, mais chacun sait à qui demander.

Des portraits de ce qu’un agent peut devenir, chacun avec les cernes du métier. Aucun n’est fourni avec ltms. La vingtième chaise est pour le vôtre.

- **Abraham le Navigateur.** Il ne perd jamais sa route. Les étoiles se souviennent pour lui.
- **Samson le Robot.** Du fort est sorti le doux. Il a gardé la recette.
- **Aaron l’Interface.** Il relie ce qui était coupé et garde trace de chaque passage.
- **Esther le Voile.** Elle se souvient de ce qui devait rester caché.
- **Shifra la Suture.** Elle se souvient de chaque premier souffle.
- **Ruth la Gardienne.** Elle garde la chronique entière, jamais résumée.
- **Joseph l’Intendant.** Il sait où tout se trouve. Parce que tout est dans l’index.
- **Néhémie le Bâtisseur.** Il bâtit des murs qui se souviennent de chaque pierre.
- **David le Défenseur.** Chaque coup est aux archives. Le bouclier apprend de chacun.
- **Esdras le Scribe.** Il écrit une fois, relit sans fin, n’écrase rien.
- **Anne la Voix.** Seules ses lèvres remuaient. Chaque mot a été gardé.
- **Yaël l’Objectif.** Elle retrouve une image par son sens.
- **Miryam la Musicienne.** Fredonnez une mesure. Elle se rappelle toute la chanson.
- **Gédéon l’Infiltré.** Il se souvient de chaque brèche : aucune attaque ne passe deux fois.
- **Moïse le Généticien.** Il se souvient de chaque séquence et ne refait jamais la même expérience.
- **Beçalel l’Ingénieur.** Il construit pour comprendre et comprend pour protéger.
- **Salomon l’Avocat.** La sagesse est un précédent qu’on a gardé.
- **Débora la Tacticienne.** Sous le palmier, chaque bataille est aux archives.
- **Élie la Liaison montante.** Après l’ouragan, le murmure d’une brise légère, gardé.
