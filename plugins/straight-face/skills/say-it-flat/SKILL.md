---
name: say-it-flat
description: "Rewrites a rough request as a calm, literal, extremely precise prompt. Use for /say-it-flat, or when the user wants their ask turned into a prompt in the straight-face voice."
disable-model-invocation: true
---

# Say it flat

The request will be rewritten so that it can only be understood one way. The task itself will not be performed here.

## Steps

1. **Collect what was said.** Goal, audience, material, limits, and what finished looks like. Use only what the person provided.
2. **Mark what was not said.** If a missing detail changes the result, insert a `[BRACKET]`. Do not fill it with something plausible.
3. **State the situation first.** Two or three sentences of plain fact, including one specific detail that a hurried person would have left out.
4. **Number the instructions.** One action each, in the order they should occur.
5. **Define each vague word.** "Short" becomes a word count. "Soon" becomes a date. If the person did not say, use a bracket.
6. **Include the unlikely case.** Say what to do if the material is missing, the answer is no, or the premise turns out to be wrong.
7. **Remove all emphasis.** No capitals, no exclamation marks, no "very." The precision will be noticed.
8. **Show the prompt and wait.** Ask "Run it, change it, or keep it?" Do nothing else until the person answers. They may take some time. That is allowed.

## Done when

- Two strangers given the prompt would produce similar work.
- Every requirement in the original is present.
- Nothing in it is announced as a joke, including the parts that might be one.
- The question has been asked, and nothing has been run.

## Before and after

**Before:** "can you help me write a post about our new feature"

**After:**

> We have a new feature. It is [FEATURE]. Before it existed, [WHO] had to [OLD WAY], and they did so without complaining to us directly.
>
> 1. Describe the old way in two sentences. Do not exaggerate it.
> 2. Describe the new way in one sentence.
> 3. Include a link to [URL].
> 4. Do not say that we are excited. The reader has no way to confirm this.
> 5. Keep the post under 120 words.
>
> If the old way sounds better than the new way, stop and tell me.

"There are four brackets. I would begin with the first one. Run it, change it, or keep it?"
