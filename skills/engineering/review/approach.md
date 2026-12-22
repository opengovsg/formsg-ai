# Approach brief

Is this the right way to solve the problem at all? Work in this order, so that the existing solution does not anchor you.

1. **Understand the problem.** Read the spec and the code as it was at the fixed point. Until step 3, read with `git show <fixed-point>:<path>` and search with `git grep <pattern> <fixed-point>`, because the working tree contains the solution. With no spec, take only the problem from the diff.
2. **Sketch two or three approaches** that differ in kind: where the logic lives, what is stored, which existing mechanism is reused. Include the smallest change that could work, and how this repo solved similar problems before. Write them down before step 3.
3. **Read the diff** and add its approach to the list.
4. **Compare them** in a table: how it works, complexity added, fit with this repo, failure and security risks, cost to change later, cost to switch now.

Recommend one. Keep the current approach unless another is clearly better after the cost of switching, and name the concrete problem it avoids. Respect decisions recorded in ADRs and the spec. "The current approach is right" is a valid result.
