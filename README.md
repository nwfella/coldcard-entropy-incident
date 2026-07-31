# ColdCard Entropy Incident

**Live page:** https://nwfella.github.io/coldcard-entropy-incident/

A detailed write-up of the July 2026 ColdCard seed-entropy vulnerability — the ~594 BTC / $38M on-chain sweep it enabled, the root cause (a `#ifndef` check that silently swapped the hardware TRNG for a non-cryptographic PRNG for 4+ years), the full scope of affected devices, and calm, step-by-step remediation.

## TL;DR

- **July 30, 2026, ~01:31–01:56 UTC:** 500 single-signature wallets, 1,324 UTXOs, ~594.5 BTC (~$38M) drained in ~25 minutes. All victims held seeds generated on ColdCards running firmware from March 2021 onward.
- **Root cause:** firmware seed generation resolved to MicroPython's software PRNG (Yasmarang) instead of the STM32 hardware TRNG. Mk2/Mk3 effective entropy ≈ 2⁴⁰; Mk4/Q/Mk5 ≈ 2⁷² (expected 2¹²⁸).
- **Fixed firmware (released Jul 31, 2026):** Mk3 → 4.2.0 · Mk4/Mk5 → 5.6.0 (std) / 6.6.0X (Edge) · Q → 1.5.0Q (std) / 6.6.0QX (Edge).
- **Updating does NOT repair existing seeds.** Affected users must generate a brand-new seed on patched firmware and migrate funds — unless they added ≥50 independent private dice rolls or a strong unique BIP-39 passphrase.
- **Not affected:** Mk1, pre-v4.0.0 Mk2/Mk3 seeds, TAPSIGNER/OPENDIME/SATSCARD, non-Coldcard devices (but a bad seed restored into any device stays bad).

## Sections

1. What happened — the 25-minute sweep
2. Timeline of a four-year-old bug meeting reality
3. Root cause — how a 40-bit seed got shipped for 4+ years
4. Scope — what's affected, what isn't
5. Are you affected? A five-minute checklist
6. Remediation — step by step (A/B/C/D options, multisig edge case)
7. Upgrading firmware — and verifying it
8. Hardening — never rely on one vendor's randomness again
9. The stolen coins & the ongoing investigation
10. Sources & further reading

## Disclaimer

Community write-up for educational purposes — not financial, investment, or technical advice. Verify everything against official channels ([Coinkite blog](https://blog.coinkite.com/), [coldcard.com/docs](https://coldcard.com/docs/)) before acting.
