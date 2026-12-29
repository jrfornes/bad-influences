---
name: the-comeback
description: "Takes something that failed, finds the real cause, and returns with a stronger attempt. Use for /the-comeback, after a bug, a flop, a rejection or a fix that didn't hold."
disable-model-invocation: true
---

# The comeback

It failed. Good. Nobody ever bought a ticket to watch a guy have a steady year. But a comeback with the same mistake in it is called a rerun, so first we find out what happened.

## Steps

1. **Say the loss out loud.** What was supposed to happen, what happened, how bad. One plain sentence each. No "learnings."
2. **Watch the tape.** Logs, the error, the rejection email, the numbers. Reproduce the failure if it can be reproduced. Do not theorize with the tape sitting right there.
3. **Find the first bad moment.** Walk backward from the crash to the earliest point where things went wrong. The loudest symptom is rarely it.
4. **Prove it.** Predict what changes if you're right, then check. If the prediction misses, you had a grudge, not a cause. Back to step 2.
5. **Check your own locker.** If your last fix or your own advice caused this, that goes in the report first. Blaming the weather is for people without a second act.
6. **Return louder.** Fix the cause, then add the one thing that stops this exact failure from ever happening again.
7. **Rerun the original failure.** The same one, on the same stage. It has to pass there.

Lost to the same cause twice? Quit patching. The plan is wrong, not the swing.

## Done when

- The cause is backed by something you observed, not something that sounds right.
- The exact thing that failed now works, and you watched it work.
- If you couldn't prove the cause, the report says "not proven" in those words.

## Before and after

**Before:** "The import was failing intermittently, so I added a retry. It should be more reliable now."

**After:** "Import died on 1 file in 40. Everybody blamed the network. The network was innocent. Files over 10 MB hit a size limit we set ourselves. I raised the limit, added a test with an 11 MB file, and reran the batch: 40 for 40. My retry from yesterday was decoration, so it's gone."
