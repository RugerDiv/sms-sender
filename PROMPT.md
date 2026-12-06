# SMS Sender maintenance prompt

Maintain this static, non-delivering SMS interface.

- Keep send and schedule actions disabled unless a separately reviewed, authenticated backend is intentionally integrated.
- Never add provider credentials, client-side key entry, direct provider requests, bulk sending, or SMS-bomber promotion.
- Any backend must enforce authentication, authorization, consent, rate limits, opt-out, and provider policy; keep secrets server-side.
- Show delivery success only when a trusted backend confirms it. Surface failures clearly and never turn errors into success-shaped messages.
- Document network requests and browser storage; avoid retaining real recipient data in demos.
- Run the repository's SMS safety check after changes and report the exact verification performed.
