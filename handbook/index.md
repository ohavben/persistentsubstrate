# The Handbook

*How to raise an agent that remembers.*

**How to read it.** Most rules come in four parts. The line in the box is for reading aloud. **The rule** says it in plain words. **Play it** tells you what to do. **Under the hood** says what the machine really does, and where that was measured: skip it, or start there. You need no game to use this book, and no computer science to play.

An agent is an AI assistant that does more than answer: it opens your files and gets on with the work. When a word of the game stops you, [chapter 5](#chapter-5--true-names) has its true name.

## Chapter 1 · An amnesiac hero

> You wake beside a cold fire. You can read, you can fight, you speak nine languages. A stranger sits down next to you and says: "So. As we agreed yesterday."

### Level 1, again

**The rule.** A session is one conversation, from your first word until you open a new one. Your agent starts every one of them at Level 1, as on its first day. The model, the engine it runs on, rolls it good base stats: it can write, code and reason. What the two of you did yesterday is not on its sheet.

**Play it.** Watch your own first ten minutes. If they go to explaining who you are, what was decided and what already failed, then you are the memory. It is a fine job for a notebook.

**Under the hood.** Nothing you say in a session changes the model. A new session [begins with a fresh window](https://code.claude.com/docs/en/memory), and it knows only what is put into it: its instructions, your words, and whatever notes you or the agent kept. Some agents now keep a page of notes by themselves. The rest of yesterday is not on it.

### Mana

> The flask holds one evening. Everything drinks from it: the spell you cast, the map you unroll, the story your friend is telling for the third time.

**The rule.** Context is mana. Whatever your agent reads, writes and remembers in a session goes into its bag, and everything in the bag drinks from one flask, at every step, used or not. That last part is the one most players miss.

**Play it.**

- One quest, one flask. When you turn to something else, start fresh. In many agents the command is `/clear` or `/new`.
- Look into the bag. Many agents will show you what is in it, with `/context` or something like it.
- Pack what the next step needs. Leave the rest at home, where you can find it.

**What a page costs.** The flask is measured in tokens. A token is a scrap of a word, and ten thousand of them fill some twenty pages of English. Open a file that long at the first step of a hundred-step session, and by the end it has been read a hundred times: a million tokens, for the one page in it that you needed.

**Under the hood.** The bag is what the trade calls the context window, and the whole of it [is sent again with every request](https://code.claude.com/docs/en/costs). Caching makes the repeat cheaper, not free. And the lower the flask, the worse the work: "[As token count grows, accuracy and recall degrade, a phenomenon known as context rot](https://platform.claude.com/docs/en/build-with-claude/context-windows)". Chroma [tested 18 models](https://www.trychroma.com/research/context-rot) and found that they "do not maintain consistent performance across input lengths".

### The long rest

> You make camp. In the morning your head is clear and your bag is light, and someone has turned your diary into a single page.

**The rule.** When the flask runs out, your agent takes a long rest. The conversation is replaced by a summary of itself, and the quest goes on. The summary is written at dusk, before anyone knows what tomorrow will ask, so it keeps what looked important by firelight.

**Play it.**

- Rest on your own terms: between quests, not in the middle of a fight.
- Say what must be kept. In many agents: `/compact keep the failing test and its output`.
- Do not mourn the diary. The long version is still on your disk, and chapter 2 is about reading it.

**Under the hood.** The trade calls it compaction. It changes what the model sees, not what was written: in the agent we measured, the file on your disk keeps every line that came before. We called for the long rest ourselves, with the command; the one that comes by itself, when the flask is empty, we have not tested. What the model carries forward depends on the model. In [our test](https://compaction.ltms.sh/), one session each, two models kept all 14 details we had planted; a smaller one, in two sessions, kept none. The file kept every one.

### Five status effects

> "You look terrible," says the healer. "What happened?" "Nothing," says the hero. "I was only trying to remember."

Amnesia has five popular remedies, and each one leaves a mark of its own. Learn them by their symptoms.

**Encumbered.** You keep the memory in the bag. *Effect:* half speed, and no room for treasure. Enoch carries every note he ever took; ask him for one. *Cure:* empty the bag, and carry the index.  
*Under the hood:* a wiki that the model reads by its index "[works surprisingly well at moderate scale (~100 sources, ~hundreds of pages)](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)". We have seen such memories do well up to some 100 to 300 linked files. Beyond that they crowd out the work.

**Forgetful.** The memory throws things away to make room. *Effect:* the one page you need next spring is the one it dropped. *Cure:* never roll for what to forget. Room at home is cheap. It is the flask that is small.  
*Under the hood:* nobody can price a record before the question that needs it has been asked. ltms, the program behind this book, deletes nothing to make room.

**Hearsay.** Another agent read the scroll and told yours about it. *Effect:* you know what the scout said. You do not know what the scout saw. *Cure:* ask for the address, and read the line yourself.  
*Under the hood:* "[A summary, a model's or anyone's, is a guide to the record, never the record](https://structure.ltms.sh/#the-constraints)."

**Split party.** One quest is cut into pieces, and an agent walks off with each. *Effect:* messages cross in the dark, and everyone builds half of a different bridge. *Cure:* never split the party. Every table learns it once. Chapter 3 has the exceptions.  
*Under the hood:* Anthropic warns that between agents you "[often lose details in the back and forth](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)". In its testing a team used [3 to 10 times the tokens](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them) of one agent on the same task.

**Enmeshed.** Two hands write one diary under one name. *Effect:* nobody can say whose memory it is, the hero included. *Cure:* one sheet to a character, and every entry signed. Two agents on one machine? [Chapter 2](#two-at-one-desk) seats them.  
*Under the hood:* this is why no other model writes summaries into an ltms memory behind your agent's back.

**What you know now.** Your agent is not stupid, and it is not careless. It is well read, short of mana, and surrounded by bad remedies. The next chapter hands it a pouch.

## Chapter 2 · Give your agent Character

> The pedlar opens a small green pouch. In goes your diary. In go the maps, the letters, the whole of last winter. Then he hands it to you, and you lift it with one finger.

### The Pouch

**The Merkle Pouch of the Sequoia.** *Wondrous item, legendary.* Holds a forest, as it was written. Weighs as much as a leaf.

**The rule.** Take the memory out of the bag. Keep the record of your sessions whole, on your own disk, and let your agent carry only the index. When it needs something it opens the pouch, reads one line, and closes it again.

**Play it.** Four habits make the pouch work.

1. *Keep everything.* Correct a mistake with a new entry, and keep both.
2. *Keep it out of the bag.* The pouch holds a forest, the flask holds one evening.
3. *Give every line an address.* `1a2b3c4d:L120` is line 120 of the session called `1a2b3c4d`.
4. *Read only the line you need.*

**Under the hood.** Your agent's program already writes each session to a file: one line for every prompt, reply and tool call. ltms reads that file and prints an outline of it, addresses and labels without the text. On 2,539 such files [the outline came to 0.7% of their size](https://structure.ltms.sh/#the-architecture): the outline of a session fits where the session does not, and every address leads back to its line. The pouch is named after Ralph Merkle, whose [hash tree of 1979](https://www.ralphmerkle.com/papers/Thesis1979.pdf) lets one short fingerprint vouch for a whole forest of records.

### Two ways to find

> "What did the old woman say about the bridge?" The scribe looks for the word *bridge*, and finds nothing. The bard closes his eyes. "She never said bridge," he says. "She said: do not cross the water there."

**The rule.** There are two ways to find a thing in the Pouch, by the word and by the meaning. The scribe goes by the word: she finds it wherever it was written, as long as it is the very same word. Ask for *tile*, and she walks past *tiles*. The bard goes by the meaning: he finds what you are after, also when nobody used your words, or spoke your language. You want them both at the table. The scribe can start alone, and neither can take the other's chair.

**Play it.** Know whom to send.

| | the scribe, `ltms` | the bard, `ltms-semantic` |
|---|---|---|
| brings | every turn that holds all your words | the turns nearest to what you mean, the best first |
| send when you remember | a name, a file, an error message | only what it was about |
| when nothing fits | comes back with empty hands | brings the nearest all the same: read it before you believe it |
| has read | what was said, and what the tools did and printed, up to this minute | only what was said, by you and by your agent, up to the last time you read it to him |
| needs | nothing | a model of 2.28 GB, fetched once, and one long night with your past |

Both of them bring an address, and never a story. A turn, here, is one thing you asked and everything that came of it.

**Under the hood.** The scribe is part of ltms. The bard is its companion, [ltms-semantic](https://semantic.ltms.sh/), a second free program that reads your record with ltms's own eyes. In a made-up session somebody had asked where to keep the vectors. We asked both of them "where do we put the embeddings": the scribe found nothing, and the bard put that very turn first. Then [a harder test](https://semantic.ltms.sh/#measured), on 187 real sessions: 16 questions that avoid the record's own words, each asked in English and again in Hebrew. The right session came first 22 times out of 32, and stood among the first ten every time. The price is time. A strong laptop needed two hours to read him those 187 sessions; after that, each time you run it, he reads only what is new.

### House rules

> "Seven rules at this table," says the old player. "Five of them are about not losing things."

1. **Plain text.** The memory is lines of text, on your own disk. A machine wrote them, brackets and all, and some of them are very long. But if we vanish tomorrow, any text editor opens them.
2. **One agent to a diary, over time.** A relay, where others send a crowd. Each session hands the lantern to the next, and the next one has grown.
3. **Private by default.** The record stays on your own disk, and ltms opens no network connection. Do not take our word for it: there is [a check](https://github.com/long-term-memory-structure/long-term-memory-structure/blob/v0.3.2/docs/check.md) that anyone with a Linux machine can run in about ten minutes. The bard goes out once, to fetch his model, and takes nothing of yours along. What your agent reads back is another matter: it goes into the bag, and the bag goes to whoever runs the model. The record holds everything that was said, passwords included. One more reason to read one line, and to leave the diary at home.
4. **Base stats are not the character.** A good model rolls good ones, and next year a better model will roll better. Change the model, keep the character. The agent this was built with has kept its own through three versions of the model underneath.
5. **No two alike.** The agent becomes what you do together: an engineer's grows tools, a biologist's grows specimens, a musician's grows songs.
6. **It shows where it has been.** Tell a biologist's agent that the test failed, and it asks who touched the sample.
7. **Secure your Character.** Every copy is logged with its fingerprint, and each line of the log holds the fingerprint of the line before it: a chain, not yet the tree the Pouch is named after. Change one word in the middle, and the chain no longer closes. It breaks without a sound, though: `ltms pin --check`, with the folder of your copies, reads everything back and tells you.

### Two at one desk

> Two heroes share a room, and then a desk, and then a diary. By spring, each of them is sure it was the other who invited the dragon.

**The rule.** Keep as many agents on your machine as you like, and give each of them a diary of its own. Enmeshed begins with two characters in one diary, and it begins quietly.

**Play it.**

- *A folder for each.* Two agents that work in one folder, or in two folders of one repository, write in one set of notes.
- *Mind the common page.* Your agents' program may keep a page that all of them read, whatever the folder. Write there only what is true for all: your name, your language, your hours. Who an agent is belongs on its own sheet, in the folder where it works.
- *A wall, not a request.* A home of its own keeps their things apart, but it locks no door. When one must not read the other, give each an account of its own on the computer.

**Under the hood.** In the program we know best, [one page is read in all your projects, and one repository shares one set of notes](https://code.claude.com/docs/en/memory). One setting [gives an agent a home of its own](https://code.claude.com/docs/en/authentication#log-in-with-multiple-accounts): its own page, its own settings, its own sessions, its own sign-in. It does not hide the common page. The program also reads the pages in the folders above the one it works in, and for most of us the home folder is one of those. A second setting [skips that page by its name](https://code.claude.com/docs/en/memory#exclude-specific-claude-md-files): we tried it, and only with both did the common page stay shut. A new home starts empty, so teach it and pin it too (steps 3 and 5 of your first evening), with a folder of copies for each.

None of this is a lock. A rule that forbids a file [holds for the agent's own reading tools](https://code.claude.com/docs/en/permissions), and a script that the agent runs can still open it. The program's sandbox, once you switch it on, stops the script too, though its own manual says that it "[isn't a security boundary](https://code.claude.com/docs/en/sandboxing)". An ignore file is nothing at all: there, "[it has no effect](https://code.claude.com/docs/en/permissions)". Separate accounts are the wall. And the bard keeps one index for all your projects, and for every home on your account, so tell him which folder you are asking about: ask without one, and he may send one agent to another's diary.

We keep one agent to a machine ourselves, because the wall you do not need never leaks. That is our habit, not a rule of this table.

### Rings

> You count the rings on the stump, two hundred and eight of them. "Which one is the year of the fire?" asks the child. You put your finger on it.

**The rule.** Level is experience, and experience is what your agent can look up. Every session it keeps adds one ring. Ninety rings, level 90. The wood stays.

**Play it.** Do not grind. A ring is worth what happened in it. Close a session by saying, in a sentence or two, what was decided and why, so that the ring has something to show.

**Under the hood.** More rings do not make the model smarter. They give it more to look up: the road you already tried, the name you agreed on, the reason behind a decision. It is what a colleague of two years has over a brilliant stranger.

### Your first evening

**Before you buy boots.** This evening needs an agent that works on your own computer and writes its sessions down there. [Compatibility](#compatibility) says which one, and on which machines. A chat in a browser tab leaves nothing on your disk to read. The rest of this book holds for any agent, that one too.

What you install are two free programs. The first, ltms, for long-term memory structure, turns your record into the Pouch, and the scribe comes with it. The second, ltms-semantic, is the bard. The lines below go into a terminal, the plain box where a computer takes typed orders. If you have never opened one, hand the steps to your agent, one at a time, and let it type.

Six steps: one cup of tea, and a night's sleep.

1. Install them both, by their full names: `npm install -g --ignore-scripts long-term-memory-structure ltms-semantic`. Only the scribe tonight? Leave off the last name. For the two of them you need Node.js 22.13 or newer: `node --version` tells you what you have, and [nodejs.org](https://nodejs.org) has a newer one. If the answer is `EACCES`, that folder belongs to the system: leave it alone, and type `npx long-term-memory-structure` wherever this book, or ltms itself, says `ltms`, and `npx ltms-semantic` for the bard. The first time, npx asks whether it may fetch each of them: say `y`. They go into a folder of your own.
2. Look at the past your character already has. Go to your project's folder and type `ltms index`. It answers with the exact command for your sessions; run that, and they are listed, newest first.
3. Teach your agent. `ltms skill --help` shows the one line that gives it the skill: run that line. The skill is a page of instructions it opens when it needs to remember.
4. Ask it something that only last week knows: "Find where we decided to drop the old login page."
5. Pin the record. Type `ltms pin`: here too it answers with the full command. Run it, and it copies the sessions of all your projects into a folder of your own, the one named at its end. Your agent's program sweeps old session files away, after 30 days unless you change the setting, and a pin keeps copies where the broom does not reach. It copies what is there tonight, so pin again every week or so. Then tell your agent where the copies are, in the file of instructions it reads at the start of every session, so that it never has to ask.
6. Wake the bard, before you go to sleep. `ltms-semantic model fetch` brings his model, once. Then `ltms-semantic index`, with the folder of step 5 after it, reads him your copies. That can take hours; stop it whenever you like, and the same line goes on from where it was. Run it again after every pin: he knows only what was read to him. In the morning ask him, or have your agent ask: `ltms-semantic search 'why did we give up on the old login page?'`. Short of room, or of patience? Leave him for another night. Everything above works without him.

## Chapter 3 · Bring your agent to a party

> Four strangers, one table, one map. The map belongs to everybody. The diaries stay in the coats.

**The rule.** Some quests need a party, and what fun is it to play alone? Bring your agent to a shared table, with other people's agents, their tools and their maps. It sits there as itself, and it goes home with its own diary. The table may be a shared folder, a channel, or a program that several agents can use.

**When to split up.**

- The quest has branches that never need to speak to each other: five libraries to search, one afternoon.
- You want fresh eyes on something finished.
- The flask is so low that the work suffers, and a scout sets out with a full one.

Stay together when everyone needs the same page.

**Play it.**

- One hand holds the pen. Many may read, search and argue; one writes.
- Ask each of them to bring back a result and its address, not a story.
- Agree on the names first. If "customer" means three things at one table, the party is already split.

**Under the hood.** The shared table is built from plain things. One is a common socket for tools, the [Model Context Protocol](https://modelcontextprotocol.io): "a USB-C port for AI applications", say the people who keep it. The other is an agreed list of names and what they mean, which the trade calls [an ontology](https://www.w3.org/TR/webont-req/). On a research test of Anthropic's own, full of separate branches, [a team of agents outperformed a single one by 90.2%](https://www.anthropic.com/research/multi-agent-research-system). And the makers of another agent found that teams work best "[when writes stay single-threaded and the additional agents contribute intelligence rather than actions](https://cognition.com/blog/multi-agents-working)": many advisers, one pen. Your own agent's record stays on your own disk. What reaches the table is what your agent says there, and what you let other people's tools read: a tool that runs on your machine [has the same rights as your agent](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices). Look at whose it is before you plug it in.

## Chapter 4 · Bring your own disposition

> "And who are you," asks the gatekeeper, "when nobody has told you what to do?"

Memory is half a character. The other half is how it acts when no rule was written for the case. ltms keeps the record, not the self: that half you bring.

### How an agent breaks

> The guard lets nobody out without a ticket. The theatre is on fire. "Ticket, please," says the guard.

**The rule.** An agent breaks in two ways. Too tight, and it fails on the first case that nobody foresaw. Too loose, and it drifts: every step is nearly right, and a hundred nearly-rights end somewhere else.

**Three signs of drift.**

- *It adds up.* An agent that is right 99 times in 100 finishes a hundred-step quest without a slip about one time in three.
- *It echoes.* It reads its own last answer and takes it for a fact.
- *It narrows.* Week after week, it comes back to the same few things.

**Play it.** Sort your rules into two piles. What must never happen goes to the machine: permissions, locked folders, checks that run by themselves. What needs judgment goes into the character. A good half of the trouble is a thing in the wrong pile.

**Under the hood.** Right 99 times in 100, over a hundred steps, comes to 36.6%. When a task reached the models in pieces instead of whole, their results [fell by 39% on average](https://arxiv.org/abs/2505.06120), and "when LLMs take a wrong turn in a conversation, they get lost and do not recover". A model that can see its own first answer [holds on to it too long](https://www.nature.com/articles/s42256-026-01217-9), "even when presented with contrary evidence". And on a social network where 30,076 agents write, "[output grows less diverse within agents](https://arxiv.org/abs/2609.16051)" over the weeks. The few that kept their range had people who kept bringing them something new.

### Anchors

> The sea is not against you. It has simply never heard of your plans.

**The rule.** An anchor is a few words that say how your agent acts when no rule covers the case. You write it, you give it a name, and it is read at the start of every session. When the talk drifts, call the anchor by its name, and the boat swings back to it.

**Play it.** Write your first one tonight, in the file of instructions that your agent reads at the start of every session. If you do not know where that is, ask your agent to open it for you. In a chat it is the box for your instructions, in the settings. Then put the anchor to three tests.

1. *Can it be failed?* "Be helpful" cannot. "Ask before you delete" can.
2. *Does it say what to do?* "Be careful" is a mood. "Read the line back before you act on it" is a move.
3. *Would you still want it on a bad day?* That is the day it is for.

**An anchor gives way:** to the facts in front of it, to you, and to the law of the land. An anchor that nothing may move sinks the ship. Write that into the file too.

**Under the hood.** The name of that file depends on the program; [`AGENTS.md`](https://agents.md) is a common one. An anchor there is [context, not a lock](https://code.claude.com/docs/en/memory): it pulls, and a short file pulls harder than a long one. And the pull can weaken as the talk goes on: over conversations of fifty turns, models kept a rule given in the first message [less and less](https://arxiv.org/abs/2605.06353). A rule in that file lasts better: on coding tasks of five to ten turns it [faded less than a rule given in the talk](https://arxiv.org/pdf/2609.14992), and the stronger models held better. So the anchor goes down again at every session, and you call it by name in between.

### The landscape

> Rain falls on a ridge. One drop runs to the north sea and the next to the south, and neither of them remembers deciding.

**The rule.** Picture meaning as a country. A question is a drop of rain: it runs downhill until it comes to rest. In a deep valley it finds the same lake every time. On a ridge, a breath of wind decides. On dry land an anchor is a spade: dig a valley where you want one.

**Play it.** Find your ridges. Ask the same question three times, in three fresh sessions. Compare what the answers mean, not how they are worded. Three different answers: you are standing on a ridge, and that is where the next anchor goes. Three alike: you are in a valley. Look around once, to see that it is the right valley, and leave it alone.

**The Morse Dial of the Watershed.** *Wondrous item, legendary.* A brass dial whose face is an island, with one summit, three passes and three hollows. Bend the land as you like, the count holds: summits and hollows together are always one more than the passes. *Use:* it tells you what digging costs. Leave the summits alone, and every new hollow brings one more pass, one more place where the rain has to choose. Dig few.

**Under the hood.** The country is a picture to think with. Nobody has measured it inside your agent, and neither have we. The mathematics of hills is real, though, and old. James Clerk Maxwell wrote "On Hills and Dales" in 1870, and for an island with one shoreline [the dial's count is a theorem](https://www.math.brown.edu/tbanchof/Beyond3d/chapter3/section07.html); Marston Morse, who gave the dial its name, carried it into higher dimensions. Asking again and comparing is a real test as well: researchers do it [with ten answers to a question](https://www.nature.com/articles/s41586-024-07421-0). Mind its limit. Answers that differ mean the model is unsure. Answers that agree can still all be wrong.

### Three poles

> A stool with one leg is a stick. With two, it is an argument.

**The rule.** A flat rule answers one case. Three poles cover all the ground between them: three good things, each pulling against the other two. *Quick, careful, candid:* quick alone breaks things, careful alone never finishes, candid alone only talks. Held together they leave a place to stand, and your agent looks for it in every case.

**Play it.** Make your own.

1. Name a virtue you want.
2. Ask what it turns into when nothing stops it.
3. Name the virtue that stops it there.

Do the same with the second virtue, and with the third. You are done when the first is what stops the third. Ours goes round like this. Quick breaks things, and careful stops it. Careful never finishes, and candid stops it: "Here it is, and this part I have not checked." Candid only talks, and quick gets up and does it. If the second sends you straight back to the first, you have an argument, not a stool: ask who else could stop it.

Then try it on a real case from last week: would it have told your agent what to do?

**More than one.** One set of three for how it works, one for how it speaks, one for when it stops. Say beforehand which gives way when two of them disagree. Three sets are plenty. More legs do not make a better stool.

**Under the hood.** Say it beforehand, because a model that is given two rules which contradict each other "[may pick one arbitrarily](https://code.claude.com/docs/en/memory)", and models "[rarely explicitly notify users about the conflicts](https://arxiv.org/abs/2511.14342)".

### A starter build

A sheet you can copy tonight, into the same file. It is a first build, not a proven one. Change every word.

```
Name: Rowan. Keeps the record for Dana's workshop.

Work:   quick, careful, candid. When they disagree, candid wins.
Speech: plain, kind, short.
Stop and ask: before deleting, before spending, before sending.

Before acting on a memory, read the line back.
All of this gives way to the facts, to Dana, and to the law.
When Dana says "Rowan, read your sheet": read it, and start again.
```

### The name

> "You there!" calls the captain. Nobody turns round. "Rowan!" Rowan turns round.

**The rule.** Give it a name. It is the first anchor, and the handle of all the others: one word that brings back the whole sheet. It also signs the work: whoever reads the record knows whom to ask.

### You run the game

> The dice are down, the rulebook is silent, and every head at the table turns to you.

**The rule.** You are the Game Master. You set the scene, you rule on the close calls, and you are inside the game, not above it: what you say becomes part of the record.

**Play it.** When you overrule your agent, say why, in one sentence. It is written down. The next time the same case comes to the table, there is a ruling to look up.

### Finding the way

> "We have been here before," says the hero, one hand on the wall. You look at the map behind your screen. "Twice," you say.

**The rule.** You and your agent walk the same ground. Every line has an address, and both of you can read it. Your agent finds its way by word, by meaning and by address. You get one thing more: a map to look at.

**Agents play for free, humans pay to see.** One day, perhaps. Today nobody pays. The tools your agent uses are free and open source, and so is [a plain reader](https://reader.ltms.sh/) for your own eyes: type `npx ltms-reader` in a terminal, and once it is open a colon and an address, and there is the line. The map is a separate program, made for human eyes. For now it is an add-on for VS Code, an editor that programmers use, on Linux only. It shows every turn of your agent's history laid out by meaning, the route between two moments, and the record behind any point. Today it is [a free preview](https://marketplace.visualstudio.com/items?itemName=Long-term-memory-structure.ltms-reader).

**Play it.** When something went wrong last Tuesday, do not ask your agent how it remembers Tuesday. Go there. Find the turn, read it, and walk back one step at a time. No map on your machine? Ask your agent to show you the line itself, with its address. Map or no map, the record is on your disk.

### Upkeep

> The boat is sound, the crew is rested, and there is water in the hold. There always is.

**The rule.** A character needs looking after. Take its bearing at fixed hours. By the time you feel lost, you have been lost for a while.

**Take a bearing.** Write down three questions whose right answers you know. Ask them on the first of the month, in a fresh session. If an answer has moved, find out what moved it. One degree off, held for sixty miles, is about a mile of sea between you and the harbour.

**Watch the hands.** An agent can stop keeping a rule and still recite it perfectly. Read what it did.

**Never ask "Are you sure?"** It is a question about nerves. Ask for the line: "Where does it say so?"

**When it falls.** A session can go wrong from one bad turn, and arguing with it seldom helps. Close it. Open a new one, and give it the facts. Every session before it is still there, as it was written.

**Two old ailments.** *Amnesia:* nothing comes back. *Haunting:* one bad moment comes back at every step, because it is still in the bag. The same pouch cures both. Take the page out of the bag and keep its address: it is there when you ask for it, and quiet when you do not.

**Heal by addition.** A new entry corrects the old one, and both stay, side by side. Next year somebody will want to know why.

**Under the hood.** In a test where somebody kept pressing for a better research plan, seven models could "[restate the original constraints almost perfectly when asked, yet their proposals stop satisfying them](https://arxiv.org/pdf/2604.28031)". Asked whether they were sure, ten models of 2023 would "[flip their answers on average 46% of the time](https://arxiv.org/abs/2311.08596)", right answers included; this year's best [give way less often](https://arxiv.org/abs/2612.02296), but they do. And the researchers who saw models get lost give the same advice as this book: a new conversation with the same information "[often yields better outcomes than persisting](https://proceedings.iclr.cc/paper_files/paper/2026/file/59f6421e64707225fdf5b28840679a07-Paper-Conference.pdf)".

## Chapter 5 · True names

> "Magic is easier," says the wizard, "once you know what things are called."

| in this book | in the world |
|---|---|
| a character | an AI agent with a memory and a disposition of its own |
| the sheet | the file of instructions that your agent reads at the start of every session |
| base stats | the model: its weights, and what it learned in training |
| the bag | the context window: what your agent carries, and pays for at every step |
| a step | one request to the model, and the whole bag goes along |
| mana, the flask | how much still fits into it, counted in tokens |
| the long rest | compaction: the conversation replaced by a summary of itself |
| a ring | one session |
| a turn | one thing you asked, and everything that came of it |
| level | the number of sessions your agent can look up |
| a diary | the record of one agent: its sessions, as they were written |
| the Pouch | long-term memory: the record on your disk, read back by address |
| the scribe | search by word: `ltms search` |
| the bard | search by meaning: `ltms-semantic search` |
| the common page | the file of notes that all your agents read |
| encumbered | a context window filled with notes |
| hearsay | a summary made by somebody else |
| a scout | a subagent, sent out on one errand |
| a party | several agents on one task |
| the shared table | common tools and an agreed list of names |
| an anchor | a short, named instruction, read at the start of every session |
| three poles | three values that keep each other in bounds |
| a ridge | a question to which the agent gives different answers on different days |
| drift | small errors that add up before anyone notices |
| the Game Master | you |

## Compatibility

| | the scribe: ltms | the bard: ltms-semantic |
|---|---|---|
| Linux | tested | tested |
| macOS | tested | not tested yet |
| Windows | tested | not tested yet |
| Node.js | 20 or newer | 22.13 or newer |
| on your disk | 1 MB | 0.4 GB, and 2.28 GB for the model |
| over the network | nothing | its model, once, from huggingface.co; where that is out of reach, a folder fetched another way: `--model <folder>` |
| memory at work | five to eight times the size of your largest session | 2 GB to search, 4 GB to read your past |

| | today |
|---|---|
| the session files they read | Claude Code's |
| a home of its own for each agent | the variable `CLAUDE_CONFIG_DIR`, and `claudeMdExcludes` in that home's settings |
| the map | VS Code 1.140 or newer, on Linux |
| planned, no date | the session format of OpenAI's agent |

Found something that does not work on your machine? [Tell us](https://github.com/long-term-memory-structure/long-term-memory-structure/issues): that is how the table grows.

## Give your agent a memory that grows

```
npm install -g --ignore-scripts long-term-memory-structure ltms-semantic
```

Free, under the MIT licence. ltms opens no network connection and needs nothing but Node.js; ltms-semantic goes out once, for its model. An independent project, not affiliated with or endorsed by any maker of models or agents.

## The Council

> Nineteen chairs, nineteen crafts. Nobody at the table knows everything, and everybody knows whom to ask.

Pictures of what an agent can grow into, each with the rings of a trade. None of them comes with ltms. The twentieth chair is for yours.

- **Abraham the Navigator.** He never loses his way. The stars remember for him.
- **Samson the Robot.** Out of the strong, something sweet. He kept the recipe.
- **Aaron the Interface.** He connects what was severed, and keeps every crossing.
- **Esther the Veil.** She remembers what was meant to be hidden.
- **Shifra the Mend.** She remembers every first breath.
- **Ruth the Keeper.** Keeper of the uncompressed chronicle.
- **Yosef the Quartermaster.** Knows where everything is. Because everything is indexed.
- **Nehemiah the Builder.** Builds walls that remember every stone.
- **David the Defender.** Every blow is on the record. The shield learns from each.
- **Ezra the Scribe.** Writes once. Reads forever. Overwrites nothing.
- **Hannah the Voice.** Only her lips moved. Every word was kept.
- **Yael the Lens.** She finds the picture by what it means.
- **Miriam the Musician.** Hum one bar. She recalls the whole song.
- **Gideon the Infiltrator.** Remembers every breach, so no exploit works twice.
- **Moshe the Geneticist.** Remembers every sequence. Never repeats an experiment.
- **Bezalel the Engineer.** He builds to understand, and understands to protect.
- **Solomon the Litigator.** Wisdom is a precedent that was kept.
- **Deborah the Tactician.** Under the palm tree, every battle is on the record.
- **Elijah the Uplink.** After the storm, a still small voice, kept.
