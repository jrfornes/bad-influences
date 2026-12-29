---
name: dry-run
description: "Builds a small replica of a situation and practices on it before the real one. Use for /dry-run, before a launch, migration, presentation, negotiation or anything expensive to get wrong."
disable-model-invocation: true
---

# Dry run

Many things go badly because the first time they happen is also the only time. That can be corrected by having them happen earlier, somewhere else, at a smaller size.

## Steps

1. **Name the moment that matters.** Not the whole event. The part where it could go wrong and could not be taken back.
2. **Build the replica.** Copy what affects the outcome and leave out the rest. For a migration, this is a copy of the data. For a conversation, it is the opening line and the likely replies. For a launch, it is the page, a test account, and someone unfamiliar with both.
3. **List the differences.** Write down each way the replica is not the real thing. This list will be needed in step 6.
4. **Run it from start to finish.** Do not skip the boring parts. Record what happened, not what was meant to happen.
5. **Run it again with something wrong.** Remove a file. Arrive late. Have the other person say no immediately.
6. **Adjust the real plan.** For each problem found, make one change. For each difference in step 3, state what remains untested.

If you are playing another person's part, say that it is a guess. You do not know what they will say. Nobody does, which is why this skill exists.

Never connect the replica to anything real. Check this before step 4, and not during it.

## Done when

- The replica was run at least twice, once with a fault.
- Every problem found has a matching change to the plan.
- The list of what was not tested is included with the result.

## Before and after

**Before:** "The migration script looks good. I think we're ready to run it on production."

**After:** "I made a copy of the database and ran the migration on the copy. It finished in six minutes. I ran it a second time and disconnected it halfway. It didn't resume. It began again from the start and created 212 customers who already existed. The script now checks for them first. The copy had no live traffic, so that part has not been tested."
