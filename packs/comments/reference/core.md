---
surface: communication
tier: core
languages: all
---

- [record-hidden-decisions] Let names and structure explain the logic, and write implementation comments only for decisions the code cannot show.
  prefer: # Leave pending orders untouched so merchants can retry a payment.
  avoid: # Iterate through paid orders.
- [remove-narration] Remove comments that only narrate the code from the code you added or changed before handing off.
