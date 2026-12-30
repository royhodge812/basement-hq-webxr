---
title: Basement HQ Policy
version: 1
chair: Chair
status: active
---

# Basement HQ Policy

Guardrails, verification, and consent for the Basement HQ command room and
every agent rank that works in it. One source of truth: boards, stream
overlays, and future AR HUD surfaces read this file and `legend.md`;
they do not hardcode their own meanings.

## Verification chain

- Verified means proof on file: a log, a receipt, a passing test, a
  read-back from the system itself. A claim without proof does not go up.
- Nobody verifies their own work. Specialists produce, the Chief of Staff
  checks, the chair approves.
- Rank rises only by the chair's word, only with a locked authority scope.

## Consent and guardrails

- Consequential actions — spend, send, post, publish, file, provision,
  delete, share, change an account, sign — require the chair's explicit
  yes on that specific item.
- Prove access before promising entry: a harmless read first, then small
  reversible steps. A pattern-matching safeguard cannot see ownership or
  intent; documented consent, scoped permissions, and an audit trail are
  how legitimate work stays distinguishable from an attack pattern.
- Safety before publish: personal names, contact details, and network
  addresses are scrubbed from source before any public deploy, not merely
  hidden on screen. Verify the scrub by searching the built file.

## Web of Trust

Trust here follows the web-of-trust model: no central authority vouches
for everyone; identity is established by signatures and vouches between
parties, trust can be transitive within limits the chair sets, and a
vouch can be revoked publicly when a key or a person leaves. Candidates
are unsigned until the chair seats them.

Known pseudonym pairs and their source research are recorded privately by the chair and cited in the private record, not on public surfaces.


## Public sharing gate (chair, Dec 30, 2026)

Safety precautions policy in place before sharing — always. Nothing goes
public until all three pass, in order:

1. Scrub: personal names, aliases, IPs, and identifying details removed from
   the source itself, not merely hidden on screen. Role labels public,
   names private.
2. Verify: the built artifact is searched for the scrubbed terms; zero hits
   required. History is included — a clean present with a dirty past is not
   clean. If history carries what the present removed, rewrite or replace
   before sharing.
3. Chair's yes: explicit approval on that exact item, after steps 1-2 pass.

Policy before sharing, every time. Scrub-check is a gate, not a cleanup
step after.

## Citations

- Zimmermann, P. (1995). *The Official PGP User's Guide*. MIT Press —
  web of trust, key signing, trust levels, revocation.
- RFC 9580, *OpenPGP* (2024) — current OpenPGP standard, successor to
  RFC 4880; signature and trust packet definitions.
- Saltzer, J. H. & Schroeder, M. D. (1975). "The Protection of
  Information in Computer Systems." *Proceedings of the IEEE* 63(9) —
  least privilege, complete mediation, audit.
