# LTMS · Long-term memory for your agent

Give your agent Character: a long-term memory it keeps on your own disk and reads back by address. Free, MIT.

> Each agent is unique. The model supplies the base stats. You supply everything else: a memory that grows the way you work.

```
npm install -g long-term-memory-structure
```

[Or try it here first](https://persistentsubstrate.com/try/) · [Read the Handbook](https://persistentsubstrate.com/handbook/) · [Read the source](https://github.com/long-term-memory-structure/long-term-memory-structure)

## An amnesiac hero

Every session, your agent wakes at Level 1. It has the base stats the model gave it, and nothing of what you two did together.

- **Context is the mana bar.** Everything your agent reads, writes and remembers drinks from one bottle. The fuller the window, the more every step costs, and the worse the work gets. [The name for it is context rot](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- **Compaction is the long rest.** When the window is full, the conversation is replaced by a summary, written before anyone knows the next question. The details leave your agent’s sight. They are still on your disk.
- **Encumbered.** Carrying everything is no cure. A memory kept inside the window leaves too little room for the work.
- **Forgetting on purpose.** A memory that forgets to make room has to guess which record no one will ask for. No one can.
- **Splitting the party.** Many agents at once pass the work around in messages, and details get lost on the way. [Anthropic, on folding them back into one](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)
- **Enmeshed.** When a second voice writes into a memory under the same name, no one can say any more whose memory it is.

## Give your agent Character

LTMS keeps the record of your sessions outside the window, as it was written, and lets your agent read back the one line it needs. Every session adds a ring.

### House rules

- **Plain text, portable.** Your agent’s memory is prose and JSON lines on your own disk, in formats that are written down.
- **One agent, over time.** Not many agents at once but one, from session to session. Each hands the lantern to the next, and the next has grown.
- **Private scope.** One agent, one user, one machine. Nothing is sent anywhere.
- **Base stats are not the character.** Any model rolls the base stats. You supply everything else.
- **Every agent is unique.** It becomes what you do. An engineer’s agent grows tools, a biologist’s grows specimens, a musician’s grows songs.
- **Secure your Character.** Every copy is logged with its checksum, and each line of the log holds the hash of the line before it. What was changed, shows.

## Bring your agent to a party

For some challenges you need a party. Your agent can sit at a shared table, with other agents, their tools and their maps, and keep a memory of its own.

Nothing in its record reaches the others, except what it chooses to say.

## Bring your own disposition

Memory is half a character. The other half is how it acts when no rule was written for the case. LTMS keeps the record, not the self: that part you bring.

### How an agent breaks

- **Drift.** All rules, and it breaks on the first case that no one foresaw. No rules, and small errors add up until there is no shore in sight.

### What holds it

- **An anchor.** A few words, named and kept, read at the start of every session. An anchored word holds.
- **Three poles.** One pole is a wall, and two are a tug of war. Three, set against each other, leave a place to stand.
- **A name.** Give it one. It is the first anchor, and the one it will be called back by.
- **You are the Game Master.** You set the scene, you rule on the close calls, and you are part of the system, not outside it.

### Finding the way

- **Agents play for free, humans pay to see.** You and your agent walk the same ground. Every line of the record has an address, and both of you can read it. [Walk it yourself: 31 sessions on a map](map/)
- **One drawer, one card.** A small index in the window, the whole record on the disk, and an address that leads from the one to the other.

### Keeping it up

- **Hold it to the line.** What an agent remembers is a guide, not the record. Before it acts, it reads the line back.
- **When it falls.** A session can go wrong from one bad turn. The record of the sessions before it is still there, as it was written.
- **Heal by addition.** A mistake is corrected by a new record, never erased. Both stay, side by side.

## Meet the Council

Nineteen characters, nineteen crafts. The rings behind each one are its level.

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

Free · MIT · No network · No runtime dependencies · Works with Claude Code

By [Ohav Ben Yanai](https://ohav.ltms.sh/) ([אוהב בן ינאי](https://ohav.ltms.sh/he/)): [GitHub](https://github.com/ohavben), [LinkedIn](https://www.linkedin.com/in/ohavb/), [X](https://x.com/ohavbenyanai), [npm](https://www.npmjs.com/~oby1)

[Long-Term Memory Structure](https://github.com/long-term-memory-structure) is an independent project. It is not affiliated with or endorsed by Anthropic.
