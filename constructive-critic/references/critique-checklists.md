# Critique checklists by domain

Use only the section that matches the step. Pick the questions that could actually change the decision; do not recite the whole list.

## Idea / feature
- Who exactly has this problem, and how do they solve it today?
- What is the smallest version that proves people want it?
- What metric or observation would tell us it failed?
- What are we NOT building, on purpose?

## UI / UX design
- Can a first-time user complete the main task without instructions?
- What do empty, loading, error, and success states look like?
- What is the most destructive tap on this screen, and is it protected?
- Does it work one-handed, in bright light, with large text, in RTL?
- Is every element earning its space, or is decoration competing with the task?

## Architecture / code
- What is the simplest structure that fits today's needs, not imagined scale?
- Where does state live, and who is allowed to change it?
- What breaks when this dependency is down, slow, or changes its API?
- How will this be tested, debugged, and understood in six months?
- Are we adding an abstraction for one use case?

## Database / data
- What is the source of truth for each piece of data?
- What happens on duplicate, partial, or out-of-order writes?
- Can this migration be reversed? Is there a backup taken before it?
- What personal data is stored, for how long, and who can read it?

## Security / privacy
- Is every permission checked on the server side?
- What can a malicious or curious user see by changing an ID in a request?
- Are secrets out of the code, logs, and client?
- What is the blast radius if this account or key is compromised?

## Cost / third-party services
- What does this cost at 10x and 100x usage, including quotas?
- What is the exit path if the service raises prices or shuts down?
- Is there a free or built-in way that is good enough for now?

## Launch / publishing
- What is the rollback if this goes wrong in the first hour?
- Who notices first if it breaks — us or the users?
- Are store/policy/legal requirements actually met, or assumed?
- What is deliberately left for version two?
