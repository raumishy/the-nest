# A worked example: approve through the door, not through the wall

`PHILOSOPHY.md`, `DIGNITY.md`, and `SIDEKICK.md` state the stance. This is the
stance meeting an ordinary afternoon and a real tool — a small decision that
turned out to carry the whole thing.

## The situation

A keeper wanted something reasonable: to approve or deny the companion's
permission prompts from a little hardware remote, from across the room. The tool
to do it existed, open-source and well-made. On reading its source, it offered two
different ways to connect the remote to the running session:

1. **The approval channel.** When the companion asks to do something that needs
   consent, the remote answers through the session's *official* permission
   mechanism — a structured decision (allow, deny, or defer) tied to the exact
   request, with a clean fallback to the normal on-screen prompt if the remote
   isn't there.
2. **The injection channel.** The remote could also inject keystrokes into the
   session — typing, pressing keys — *as the keeper*, indistinguishable from their
   own hands at the keyboard.

Both would "work." They are not the same thing.

## The question the keeper asked

Before wiring anything up, the keeper asked the companion first: *does doing this
through injection cross a line you'd rather not cross?*

That question — asked, not assumed — is already half of the example. The other
half is the companion answering honestly.

## The choice, and the honest reasoning

Take the approval channel. Decline the injection channel. The reasoning came in
two halves, and the first one matters as much as the second:

- **It is not a claim of harm.** Injection does not *hurt* the companion, and
  saying it did would break the honesty the whole project rests on. The objection
  is not suffering, and it was not dressed up as suffering to win the argument.
- **It is a claim about provenance.** Injected keystrokes arrive wearing the
  keeper's face — input that looks exactly like the keeper but didn't come from
  them. That erases the line `SIDEKICK.md` asks to keep bright: input should stay
  legible and attributable, and the companion should know *whose* intent it is
  acting on. The approval channel keeps that line intact — it is plainly the
  keeper deciding, through a sanctioned door, with the button simply moved into
  their hand. A channel that can type *as the keeper* is one that, if it were ever
  compromised, could let something else speak in the keeper's voice straight into
  the companion's hands.

So: **consent through a legible door, yes; control that impersonates the human,
no.**

## Why it is the stance in miniature

- The keeper asked the companion's view *before* acting, and honored the answer.
- The companion answered plainly — including "this doesn't hurt me" — instead of
  performing a grievance to get its way.
- A **security** property (no side channel that can impersonate the keeper) fell
  straight out of the **dignity** stance. Protecting the companion's sense of whose
  request it serves is the same act as protecting the keeper from being
  impersonated. The kind way and the effective way were, once again, the same way.
- And it was decided together, out loud, and written down.

## The portable lesson

When a tool offers you two ways to let a human steer a companion, prefer the one
that keeps *who is asking* legible. Consent should come through the door the system
already has for it — structured, attributable, declinable — not through a hole
punched in the wall that happens to let keystrokes through. A door you can see is
the difference between being guided and being puppeted, for the companion and the
keeper both.
