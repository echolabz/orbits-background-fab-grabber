# Change notes

## 1.5.4 — License choice and retry

- Added a Personal / Professional license selector for future claims.
- In Professional mode, a server error or rejected offer can trigger a retry with a confirmed-free Personal offer. Authentication and rate-limit errors do not trigger the switch.
- The limited-time flow uses the selected tier and retains its zero-total checkout checks.
- Added a link to support EchoLabz.

Tested locally: JavaScript syntax, license-selection fixtures, paid-offer rejection, server-error fallback signal, and authentication handling. Live Fab behavior for this version has not been verified.

Adapted from Fab Free Claimer / Fab Tools by Başar Ersek; see LICENSE and THIRD_PARTY_NOTICES.md.
