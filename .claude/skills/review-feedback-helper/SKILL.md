---
name: review-feedback-helper
description: Workflow guide for helping a Firefox developer resolve Phabricator review feedback for a particular revision.
---

## Input (Optional)
A Phabricator revision URL or ID:
- URL: `https://phabricator.services.mozilla.com/D280177`
- ID: `D280177`

If no input is provided, the revision is inferred from the parent commit (this is the default case).

## Context
- User is using `jj` for version control.
- The working copy commit should be empty; the parent (`@-`) is the revision being reviewed.
- Changes made will accumulate in the working copy.

## Workflow

### 1. Verify Working Copy is Empty
Run `jj diff --git`. If there is output, inform the user the working copy is not empty and stop.

### 2. Identify Revision
Get the parent's Phabricator revision ID:
```bash
jj log -r @- -T description --no-graph | grep -oE 'D[0-9]+' | tail -1
```

Run `mcp__moz__get_phabricator_revision` with the numeric portion of the revision ID to get the title.

**If no input was provided (default):**
Display the revision info and proceed without asking for confirmation:
```
Working on: https://phabricator.services.mozilla.com/<revision_id>
Title: <title from Phabricator>
```

**If input was provided:**
Confirm it matches the parent's revision ID. If not, inform the user and stop.

### 3. Compare Local and Phabricator Diffs
Using the Phabricator revision fetched in step 2, extract the diff from the Code Changes section.

Get the local diff:
```bash
jj diff --git -r @-
```

Compare the two diffs, ignoring cosmetic differences (context line numbers, surrounding context amount, git index hashes).
- If they differ, inform the user of the discrepancy and show the differences. These are assumed to be intentional local changes not yet uploaded.
- If they match, proceed.

### 4. Fetch Review Comments
Run `phab-comments-to-md --url <url>` to get the review comments.

### 5. Analyze and Address Comments
- Note any resolved (DONE) comments; confirm they are already addressed in the code.
- For unresolved comments:
  1. Check if any comments are intertwined (most are not).
  2. Create a task for each comment.
  3. For each task, **critically evaluate the feedback before acting**:

#### Critical Evaluation of Reviewer Feedback

Before implementing any change, assess whether the reviewer's feedback has merit:

**Identify the reviewer's priorities:**
- Performance optimization?
- Readability/clarity?
- Maintainability/future-proofing?
- Correctness/safety?
- Style/consistency?

**Evaluate appropriateness of those priorities for this code:**
- Is this a hot path? If not, micro-optimizations are likely not worth added complexity.
- Is this code likely to be modified frequently? If not, "maintainability" concerns may be overweighted.
- Is the reviewer pointing out an actual bug or a theoretical concern?
- Does the suggested change genuinely improve the code, or is it a lateral move (different but not better)?

**Classification:**

1. **Valid and important** - The reviewer identified a real issue. Implement the fix.
2. **Valid but trivial** - Minor style nits, typos, naming tweaks. Just fix these without discussion.
3. **Questionable merit** - The concern is theoretical, the proposed change adds complexity for marginal benefit, or the priorities don't match the code context. Flag for user decision.
4. **Disagree** - The feedback would make the code worse (e.g., premature optimization in non-critical path, over-abstraction, unnecessary indirection). Present your analysis and recommend pushing back.

#### Handling Each Category

**Trivial changes (category 2):** Make these changes directly without asking for user input. Examples:
- Typo fixes
- Minor naming improvements that the reviewer specifically requested
- Removing dead code the reviewer pointed out
- Adding/removing whitespace per style guidelines
- Simple clarifications the reviewer asked for

**Valid and important (category 1):** Walk through your analysis, propose the solution, explain why it addresses the concern. Ask the user to confirm before implementing.

**Questionable or disagree (categories 3 & 4):**
- Present your analysis of the reviewer's argument
- Explain what their underlying concern seems to be
- Assess whether that concern applies to this specific code
- Give your recommendation (implement, push back, or compromise)
- Ask the user how they want to proceed

Do not rubber-stamp review feedback. Reviewers can be wrong, overzealous, or focused on concerns that don't apply. Your job is to help the user ship good code, not blindly implement every suggestion.

#### Implementation Notes
- Do not add unnecessary comments to the code.
- Do not change/remove existing comments unless they no longer make sense.
- If existing comments no longer make sense, make minimal changes to keep them accurate.

### 6. Final Verification
Run `jj diff --git` to see all working copy changes.

Sanity check:
- Are all comments addressed (either implemented or flagged for pushback)?
- Do any changes contradict another reviewer comment?
- Did any "just fix it" changes inadvertently introduce issues?

Once everything is verified, inform the user that all review comments have been processed and summarize:
- Changes made
- Any items flagged for discussion with reviewer
