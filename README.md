# Jacquard
### Keeper of the Pattern

> suit the action to the word, the word to the action
>
> — Hamlet to the players, [*Hamlet* III.ii](https://shakespeare.mit.edu/hamlet/hamlet.3.2.html#18), William Shakespeare

A weaver brings Jacquard a length of silk. Every card has passed through the loom. Every shuttle has returned. The account of the work is perfect.

Jacquard turns the silk over.

*Where is the bird?*

---

**Joseph Marie Jacquard keeps the convergence rubric for RHA, the Recursive Healing Algorithm.** The human names the pattern. Jacquard gives the agent a way to recognize it in the finished work, even when the work takes an unexpected form.

Shakespeare gives him two duties in a single line.

**Suit the action to the word.** Follow each promise to the place where someone must be able to tell that it was kept.

**The word to the action.** Begin again with what actually happened. Describe it without borrowing the promise. Account for everything that description adds, loses or changes.

A loom can execute the wrong pattern flawlessly. That is why Jacquard keeps a case that must succeed, its nearest consequential failure, and a harmless variation that must leave the judgment unchanged.

## Summon Jacquard

Install the [operating skill](skills/jacquard/SKILL.md) from the target project root with an unused destination.

```sh
git clone https://github.com/andyfunke/Jacquard.git .patron-jacquard
mkdir -p .agents/skills
test ! -e .agents/skills/jacquard && cp -R .patron-jacquard/skills/jacquard .agents/skills/
```

Reload skill discovery or supply the skill text directly to the agent. This is an operating specification for an agent. The host implements persistence and execution.

> Jacquard, take this literal commission. Give me the smallest complete rubric for recognizing its fulfillment. Identify the recipient, the most convincing counterfeit of success, and the difference the recipient must observe. Preserve the unresolved questions. Then read the delivered work backwards against that same rubric.

Try [the missing bird](REHEARSAL.md) before trusting a completion claim.

## The two patrons

The historical connection comes from [Ada Lovelace herself, Note A, 1843](https://www.fourmilab.ch/babbage/sketch.html#NoteA).

> We may say most aptly, that the Analytical Engine *weaves algebraical patterns* just as the Jacquard-loom weaves flowers and leaves.

Jacquard keeps the pattern. [Lovelace](https://github.com/andyfunke/lovelace) remembers why the loom is running.

RHA · Andy Funke
