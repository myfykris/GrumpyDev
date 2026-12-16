# Splitting a review across subagents

Use this only when the target and the code it touches are more than you can
read in one session.

- Map the target yourself first (see Boundaries in SKILL.md). Split along unit
  boundaries, into as few parts as will do, and assign every part.
- Give each subagent the path of SKILL.md, `.grump`, its part, and what the
  user asked for and said matters, in the user's words. Tell it to return
  findings and write nothing.
- Check each returned finding against the code before you report it. Then do
  the search in Cover the whole target across all parts yourself.
- You alone assign IDs, write the ledger and decide the verdict. Name any part
  nobody read under Not checked.
