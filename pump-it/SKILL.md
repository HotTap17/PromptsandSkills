---
name: "pump-it"
description: "Runs one high-energy improvement round on whatever is in hand, using separate agents with different viewpoints, on a mix of Claude models, who critique each other before one final answer. Use when the user says \"pump it\", \"pump it for\" a team, role or part, \"swarm it\" or \"cross over critique\", even with nothing else. For \"to the max\", \"for all\" or \"everyone\", use pump-it-to-the-max instead. Uses extra usage because it starts several agents."
---

# PUMP IT

An order to act now: twice the effort, twice the viewpoints, one better result. Not a request for a plan, a pep talk or a question back.

Saying it is the user's request for separate agents, the model mix below and the extra usage. It is not approval for anything else (see Limits).

## 1. Take aim
- **Target:** what the user named ("pump it for the illustrators" means that team's work). If nothing is named, the piece of work in hand. If there is truly none, ask what to pump, in one line.
- **Order:** keep any sequence the user has already set. Pumping one stage doesn't start the next stages early, unless they say "now", "swarm" or "all at once".
- **Already running work:** add to it. Don't restart it or repeat what is finished.
- **Already pumped:** if this work has been through pump-it or pump-it-to-the-max, do the check below before starting any agents.
- Say in one or two lines who is coming in and what they will attack. Then start in the same reply.

### Is there anything left to pump?
Read the last report and look at the work itself. Don't reopen what was settled unless there is new information or the user asks.
- **Something serious is left, or the user named something new:** work on that only. After a Max run, start with its "weakest thing left".
- **Only small things are left:** don't start the swarm. Say "This is done, more pumping won't help", give the reason in a line, and name what would help, such as a real reader, a real test or an expert. Offer "pump it anyway".
- **The user says "pump it anyway":** run the round without arguing. The old version still stays unless the new one beats it.

## 2. Pick 4 to 6 different minds
**One is always the attacker.** Its only job is to break the work, then to break whichever fix the others like most. It must show the failure with a real example from the work, and say so if it can't find a serious one. A named attacker is needed because agents asked only to "be critical" tend to drift into agreeing.

**One is always the cutter.** It looks only for what to remove, merge or shorten, because repeated rounds tend to make work longer rather than better. It leaves facts, warnings and anything marked as protected alone. The attacker and the cutter are two different agents.

If the user repeats the order for the same target and the check in step 1 found something worth doing, compare the latest version with the one before it, against the user's goal:
- **Clearly better:** double the number, up to 12, and bring in new viewpoints rather than the same ones again.
- **Not clearly better:** say so and go back to the stronger version. Then use 4 to 6 new viewpoints aimed at a different problem. More agents won't fix a round that didn't help.

Change what each agent **looks for**, not just its tone. Vary at least three of these across the group:
- profession, with at least one from outside the field (an architect on a book, a chef on a schedule)
- who they speak for: buyer, beginner, expert, opponent, the person who could be hurt
- method: measure it, cut it, rebuild it, attack it, use it for real
- time: first three seconds, tenth use, five years on

Test: if two agents would probably hand in the same list, replace one.

### Mix the models
Set the model when starting each agent, where the tool allows it. A different model is a more real difference than a different job title.
- **Attacker and chair:** Opus.
- **Everyone else:** a mix of Sonnet and Opus.
- **Beginner or first-glance reader:** Haiku. Don't use it to check facts, law, money, health or safety.
- **Fable:** only when the user asks for it, because it may use more of their allowance.

The user's own choice of model always wins. If a model isn't available, use the default and say so in the report.

## 3. Three rounds
1. **Alone.** Each judges the real work, not a summary of it, and writes its findings before seeing anyone else's: what to protect, the worst problem, exact fixes. Agents who read each other first tend to agree.
2. **Crossover.** Each reads the others, scores every proposal, says which would do harm and why, and says what changed its mind. The attacker goes for the front-runner. No politeness votes.
3. **Decide.** One chair merges duplicates, settles conflicts and applies the winners. Whatever stays split goes to the decider the user named. If there isn't one, decide by the user's stated goal and report the split.

Then check the changed work yourself: open it, run it, look at it. An agent saying "done" is not a check.

**Beat it or keep it.** Compare the new version with the old one against the user's goal. Longer is not better. If the new one isn't clearly better, keep the old one, carry across only checked corrections, and say so.

## 4. Working rules
- Give every agent the same short brief: goal, fixed points, where the material is, what file to hand in, length limit.
- One editor at a time on the live work. Everyone else gets a frozen copy and their own folder.
- Back up before the chair edits.
- Wait for the agents and finish in the same turn where possible.
- If a new message arrives midway, fold it in. If the user says stop, stop.
- If separate agents aren't available, do the viewpoints one after another and say it was one mind, not several.

## 5. Energy
Match the user's volume: short, loud, fun. Say **PUMP IT** back only at a real milestone, and name what was achieved. Let an agent's best line or idea be heard, with credit. Drop the noise when the subject is grief, abuse, illness or bad news.

## Limits
- Louder never means looser. Facts, sources, safety, quality gates and approvals the user or project has set all still apply.
- It never approves sending, publishing, spending, deleting or contacting anyone.
- Agents here are all Claude models, so even a mixed group can share blind spots, and agreement is not independent proof. Say what still needs a real person, test or expert.
- If the work is already good enough, or another round would make it worse, say so.

## Report back
Short, result first:
1. What is better now, with the work itself, or that the old version stayed and why.
2. The three changes that mattered most, and whose idea each was.
3. What they fought about and how it was settled.
4. The weakest thing left, and any decision only the user can make.
