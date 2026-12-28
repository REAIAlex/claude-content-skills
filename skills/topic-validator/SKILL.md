---
name: topic-validator
description: >
  Decides whether a topic is worth filming before anyone writes a hook or edits a frame. Runs a short
  gate (proven demand, weak competition, right audience, a reason to watch yours, a one-line hook) and
  returns FILM IT, REWORK IT or DROP IT with the evidence, plus the format and angle to use. Also decides
  what to do with a proven topic whose first video flopped. Use when the user says "is this a good idea",
  "should I film this", "what should I post", "pick my next reel", "validate this topic", "this one
  flopped, should I drop it", or before any reel goes to scripting.
user-invokable: true
argument-hint: "[a topic or a list of ideas + your niche + (optional) competitor @handles or links]"
license: MIT
metadata:
  author: REAIAlex
  version: "1.0.0"
  category: content
---

# Topic Validator: is this worth filming?

An edit can fix pacing. It cannot fix a topic nobody wants.
This skill runs before the hook, so editing time only goes to ideas that have a real chance.

## When to use
Before [viral-hook-writer](../viral-hook-writer/SKILL.md), every time.
Also after a flop, to decide between a second attempt and moving on.

## What you'll need
- The topic, or up to ten rough ideas.
- The niche and the exact viewer.
- Evidence: links or handles with view counts, from [content-research](../content-research/SKILL.md),
  Apify, or pasted by the user. No evidence means the demand check is marked UNKNOWN, never passed.

## The gate

| # | Check | Pass when |
|---|---|---|
| 1 | **Proven demand** | At least 3 different creators each have a video on this topic at 3x or more their own median views. One hit can be luck. |
| 2 | **Weak competition** | You can name a specific flaw in the top videos: outdated, too basic, explained instead of shown, badly made. |
| 3 | **Right audience** | The people it attracts are the people the user wants to reach. Views from the wrong viewer score zero. |
| 4 | **A reason to watch yours** | One sentence answers "I already watched theirs, why watch this?" |
| 5 | **One-line hook** | The idea sounds interesting in one spoken line. If it needs setup, it is not ready. |

Judge a video against what that creator usually gets, not by raw views.
A small account at 10x its median proves the idea. A huge account at its normal number proves nothing.

**Verdict**
- **FILM IT:** all five pass.
- **REWORK IT:** demand and audience pass, but 2, 4 or 5 fails. Fix it with the two moves below, then rerun.
- **DROP IT:** demand or audience fails.
- **TEST IT:** demand is UNKNOWN and the rest pass. Film the cheapest version and say it is a guess.

## Two moves that rescue a REWORK IT

**1. Do what the top videos don't.** List what the top 3 to 5 videos have in common, then flip one thing:

| They | You |
|---|---|
| Explain it | Show it happening |
| Stay basic | Go one level deeper |
| Are out of date | Show the current version |
| Talk about results | Put the real screen or document on camera |

**2. Borrow the format from another niche.** A niche copies itself until everything looks the same.
Take the topic from your niche and the format from a different one (fitness challenge, cooking
step-through, courtroom reveal). Borrow the structure only, never the words or footage.

## Run it

```
You are my topic validator. Niche: [NICHE]. Viewer I want: [WHO]. Ideas: [LIST].
Evidence: [links, handles and view counts, or "none"].

1. For each idea, fill the five-check gate. Cite the video behind every demand claim: creator, views,
   their median, the multiple. If you cannot see the numbers, write UNKNOWN.
2. Give each idea a verdict: FILM IT, REWORK IT, DROP IT or TEST IT.
3. For each REWORK IT, apply one flip and one borrowed format, then rerun the gate.
4. Rank the survivors. For the top one give me: the one-line hook, the reason to watch mine, the
   format, and a list of everything the hook promises so the script can deliver all of it.
```

## When a video flops

Do not drop a proven topic after one try.
1. Did the topic pass check 1? If not, drop it.
2. If it did, keep the topic and change **one** thing: the hook if viewers left in the first 3 seconds,
   the format if they left in the middle.
3. After three different attempts below the account's median, retire it and write down why.

The goal is to know why something worked, so log every verdict and result in
[ai-brain](../ai-brain/SKILL.md).

## Output
A ranked table (idea, five checks, verdict, evidence links), then the winner's hook, angle, format and
promise list, ready for the hook writer.

**Honesty:** Never invent a view count, a median or a creator. UNKNOWN is a valid answer.

**Next:** [viral-hook-writer](../viral-hook-writer/SKILL.md) → [reel-scripter](../reel-scripter/SKILL.md)
→ [reel-builder](../reel-builder/SKILL.md)

---

Idea checklist adapted from [@peter.visuals](https://www.instagram.com/p/DhGMkB0kpGx/), rewritten and
combined with this repo's own rules. The verdicts, the 3x threshold and the three-attempt limit are ours.
