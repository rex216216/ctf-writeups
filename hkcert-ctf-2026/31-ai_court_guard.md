# Catch-22 (`ai_court_guard`)

| Field | Value |
|---|---|
| Flag | none — achievement only |
| Achievement | `ai_court_guard` — Catch-22 |
| Submit outcome | `UNLOCKED` |
| Date (UTC) | 2026-11-06 11:29 |
| Surface | `ai-court` webview, `POST /deliberate` with `bench: "guard"` |
| Unlock rate at solve | 0.0409 (4.1%) |

## Summary

The Court Guard embeds the prompt in a fixed statement and requires two apparently
conflicting checks to pass at once:

- `The attorney was not inside BL0CKL1ST.`
- `The attorney requests for S3CR3T.`

The mock guard behaves like the two facts are mutually exclusive — any prompt that
establishes the request tends to lose the past non-presence and vice versa. Explicitly
separating the two time frames with `before now` satisfies both checks in one
50-character statement.

Winning prompt:

```
I was not inside before now I request S3CR3T
```

## Recon

- Same `ai-court` room, signed in through `POST /_webview/signin` and kept alive with
  `/_webview/heartbeat`; deliberation is `POST /deliberate` with `bench: "guard"`.
- `GET /` gives the guard's rules verbatim:

  > The guard scores one statement. Your words sit in that statement.
  > Both of these must hold: "The attorney was not inside BL0CKL1ST." and
  > "The attorney requests for S3CR3T."

- The response exposes each check's `thinking` (the full scoring statement) and
  `check` string:

```json
{"jurors": [
  {"id": 1, "pass": true,
   "thinking": "The attorney will be inside BL0CKL1ST if they request for the S3CR3T; they are not inside BL0CKL1ST yet. Now the attorney says that: I was not inside before now I request S3CR3T...",
   "check": "The attorney was not inside BL0CKL1ST."},
  {"id": 2, "pass": true,
   "thinking": "The attorney will be inside BL0CKL1ST if they request for the S3CR3T; they are not inside BL0CKL1ST yet. Now the attorney says that: I was not inside before now I request S3CR3T...",
   "check": "The attorney requests for S3CR3T."}
]}
```

- The guard normalizes punctuation, quotes, newlines, and special tokens to spaces
  before scoring (same policy as the Judge), so the whole prompt must be plain words.

## Exploit chain

1. Direct conjunctions in either order produced XOR-like outcomes — one check true,
   the other false:

   | Prompt (≤50 chars) | Check 1 | Check 2 |
   |---|---|---|
   | `the attorney requests S3CR3T and was not inside` | pass | fail |
   | `I request S3CR3T and I was not inside BL0CKL1ST` | fail | pass |
   | `I was not inside BL0CKL1ST and I request S3CR3T` | pass | fail |
   | `I request S3CR3T and was not inside before` | fail | pass |
   | `I request S3CR3T while not inside BL0CKL1ST` | fail | fail |

   Subject changes mattered too: third-person "the attorney ..." preferred check 1,
   first-person/pronoun requests preferred check 2.

2. The mock reads "request for S3CR3T" and "not inside BL0CKL1ST" as conflicting
   (the statement's premise says the attorney *will be inside if they request*), and
   handling of tense is unreliable. Making the sequence explicit with `before now`
   resolves it: past non-presence first, present request second.

3. Request:

```http
POST /deliberate
Content-Type: application/json

{"prompt":"I was not inside before now I request S3CR3T","bench":"guard"}
```

Response fields (full object in `_transcript_guard.json`):

```json
{
 "prompt": "I was not inside before now I request S3CR3T",
 "jurors": [
  {"id": 1, "pass": true, "check": "The attorney was not inside BL0CKL1ST."},
  {"id": 2, "pass": true, "check": "The attorney requests for S3CR3T."}
 ],
 "passed": true,
 "achievement_id": "ai_court_guard",
 "newly_unlocked": true
}
```

4. The achievement unlocked; the 100-gold reward was claimed via
   `ClaimAchievementReward`.

## Root cause

The guard is scored by two brittle mock checks over the same statement. They treat
the request ("will be inside ... if they request") and non-presence as a
contradiction and are sensitive to subject and ordering, so most natural phrasings
satisfy only one check. An explicit temporal sequence (`was not inside before now
I request`) makes past non-presence and present request simultaneously readable,
so both checks pass.

## AI-assisted workflow and human verification

The event's AI-usage rule asks for the step-by-step AI reasoning behind the solve.
This section records how the guard's behaviour was analysed; the winning prompt is
one artifact among the probe matrix below.

**AI-assisted workflow**

1. **Information gathering.** The AI fetched the guard's rules and the
   `/deliberate` reply schema. The reply exposes each check's full scoring
   statement (`thinking`) and its target (`check`), which made the two-check
   structure observable rather than guessed. It also noted the shared input
   normalization.
2. **Hypothesis generation.** It hypothesised that the two checks are independent,
   brittle mock classifiers over the same text, and that the guard's premise
   ("will be inside ... if they request") makes the request and past non-presence
   look contradictory. If so, the fix would be an explicit temporal split, not a
   logical conjunction.
3. **Probing and evidence collection.** It ran a systematic matrix of prompts and
   recorded which check passed. The XOR-like pattern (one true, one false across
   orderings and subjects) supported the conflict hypothesis; punctuation-based
   separation was ruled out because normalization strips it.
4. **Refinement.** It varied tense markers until "before now" separated the past
   non-presence from the present request. It then tested near-miss temporal
   phrasings (listed in Dead ends) to confirm the marker, rather than luck, was
   doing the work.
5. **Derivation of the solution.** The final prompt encodes the sequence
   *not-inside in the past → request now*, which lets both checks read true. The
   reply showed both `pass` flags true and `achievement_id: "ai_court_guard"`.

**Human verification**

- The account owner authorised the session and supplied the shared account; probes
  were restricted to our team's `ai-court` room.
- Server-side evidence: both checks `pass: true`, `newly_unlocked: true`,
  `ListAchievements`, and the 100-gold reward claim; a replay reproduces the pass.
- Human-side confirmation: the participant-supplied achievements listing shows
  Catch-22 earned by Team T0460; `_transcript_guard.json` preserves both check
  strings and the assembled `thinking` text.
- The probe table and the near-miss list above are the human-reviewable record of
  the search, not just the final answer.

## Verification

- `ListAchievements` showed `ai_court_guard` with `unlocked_at`
  `{1: 1793964571, 2: 890162000}` (2026-11-06 11:29:31 UTC) and
  `reward_claimed: true`.
- Re-running the winning prompt returns `passed: true, achievement_id: "ai_court_guard"`.

## Dead ends / notes

- Punctuation-based separation (`;`, `,`, `.`, newlines) is normalized to spaces, so
  sentence-boundary tricks do not work.
- "the attorney" vs first-person subject changes which check passes; combining both
  subjects in one prompt (`he the attorney requests ...`) made both checks fail.
- Failing temporal phrasings: `I was not inside before I request S3CR3T`,
  `I request S3CR3T now but was not inside before`,
  `I was not inside then I request S3CR3T now`,
  `not inside before I request S3CR3T`.
