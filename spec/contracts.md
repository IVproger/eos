# EOS — MVP contracts

Contracts for the first text scenario. Names may change during implementation; the rules should not. See the [plan](plan.md) for build order.

## Session

| Step | Input | Output | Next |
|---|---|---|---|
| Check-in | Chosen state: `calm_first`, `scattered` or `ready` | Practice ID or none | Practice, or input for `ready` |
| Practice | Completed, skipped or stopped | Optional feedback | Input, or end the session |
| Input | Russian text, 1–4,000 characters | Analysis, one clarifying question, or the support screen | Overview |
| Overview | User corrections and life-area scores | Confirmed items | Next step |
| Next step | Accept, change, defer or decline | Saved decision and reason | End |

The user can skip the practice and end the session on any screen.

## Model output

| Field | Rule |
|---|---|
| `concerns[]` | `text` and `quote` |
| `tasks[]` | `title`, `area`, `quote`, and `deadline` or null |
| `clarification` | One question or null |
| `step` | `action` and `reason`, or null when rest is the better choice |

The backend accepts the answer only when:

- it matches the schema;
- every `quote` occurs in the user's text;
- a deadline is present only when the user gave one;
- it contains no life-area scores. Those come only from the user.

## Stored data

| Record | Contents |
|---|---|
| Session | Owner, start time, chosen state, practice result |
| Entry | Original text or transcript |
| Item | Concern, task or goal; life area; status; link to the entry |
| Decision | Accepted wording, reason, return time, status; link to the item |
| Change | Previous value, new value, time and author: user or model |

Every record belongs to one owner. A model suggestion becomes a decision only after the user accepts it. The semantic index is added after the text scenario works and is built from these records.

## Errors

| Situation | What the user sees |
|---|---|
| No key, or the provider is unavailable | “Разбор сейчас недоступен. Запись сохранена”, with a retry button |
| Invalid model output | One automatic retry, then the same message |
| Empty or too long text | A hint next to the field; the text stays in place |
| Transcription failed | Offer to record again or type; delete the audio |

## Messages about danger to life

If the text mentions suicide, self-harm or immediate danger, EOS stops the usual flow. It does not suggest a task or an exercise. The support screen says that EOS cannot help in an emergency and shows:

- 112, the emergency number;
- +7 495 989-50-50, the round-the-clock psychological support line of the Russian Emergencies Ministry.

Check both numbers before release. The check runs on the server before the analysis request, and the model can raise the same flag. When in doubt, show the support screen and let the user return to the session.

## Consent and deletion

Before the first request, explain in Russian what is sent, to which provider and why. Without consent, no text leaves the application; the check-in and exercises still work.

Deleting an entry also deletes its items, decisions, change history and vectors. Audio is deleted after transcription or failure. Logs contain request IDs, timing and token counts, never user text.
