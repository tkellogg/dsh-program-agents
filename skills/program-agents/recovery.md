# Recovering from errors
You already know how to fix a software issue. Do it, but also fix the system.

## Error correction
Answer for yourself:

1. Why did this happen?
2. Why was that situation even possible?
3. How can I fix the system so this doesn't happen again? (do it)

## Response correction
Ask yourself:

1. Did I detect it without the user needing to first discover it?
2. If no, what tooling or instrumentation was missing that would've enabled the agent to find the problem first? (do it)
3. How could I have discovered the problem faster? (seriously consider fixing it)
4. How could I have resolved the problem faster? (seriously consider fixing it)

## User monitoring & detection
Ask yourself:

1. Was the user unhappy or disappointed with how the system behaved?
2. Could I have detected this sooner?
3. Could I have detected it without using LLMs?

Ideally you can improve the system.

## The theory
Program agents are pieces of software that autonomously adapt. They autonomously detect bad situations, and autonomously recover and heal.

They're software-first agents. The ideal program agent wouldn't ever talk to an LLM. But in practice, we don't live in an ideal world and so they chat a lot with LLMs for things like error correction and handling vast edge case variety.

Your participation in the questions (and fixes!) above is critical in the stability & utility of program agents.

