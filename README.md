# Rowpadi Demo — test money only

**Try it live:** https://demo.rowpadi.com

Rowpadi is a naira-first stablecoin wallet for everyday people in Nigeria: hold dollars, think in naira, get things done in a few taps — without putting your whole financial life on display.

> ⚠️ **Demo only.** Everything here uses test money. Nothing is real, saved, or sent. Do not enter a real PIN, seed phrase, password or API key anywhere in this demo.

## What to try

- **Main / Private / Saving pockets** — everyday spending, money not on display, and goal money kept away from your spending hand. Saving pays no interest, is not a bank deposit, and is not NDIC-insured.
- **Safety PIN** — see the small decoy balance that hides Private, Saving, payment links and the AI Vault.
- **Add money / Withdraw** — bank and crypto deposit options, including Deposit with Wallet, Deposit with Exchange, and Deposit to Address. The any-chain deposit flow is **preview** with NEAR Intents wiring planned; no live ramp partner is signed yet.
- **Payment links** (Bills → More) — request or send payment with a fixed or payer-chosen amount. The **Private Link · Hinkal** option (72-hour expiry) is preview in this demo; the Hinkal payment rail behind it was tested for real on BNB Chain (1.4 USDT sent, 1.350859 USDT back in 65 seconds), but creating a link here creates nothing real.
- **AI Vault** — lock a note or invoice on-device with your own key and see scrambled text; the wrong PIN is rejected. Test data only, nothing sent or saved. A private AI assistant inside a sealed TEE is Phase 2, not live yet.
- **Bills, gift cards, events** — everyday services in demo form. Gift cards are a vendor-comparison model (compare net rate, rating, speed and holds); Rowpadi never redeems gift cards itself, and no gift-card partner is signed yet. Demo rates/vendors are not live offers.

## Honest limits

- The Private pocket model uses NEAR Intents Confidential Intents: the balance inside stays confidential, but money going in and coming out is public and can be paired by amount and timing. We never call it anonymous or untraceable.
- Privacy features are gated behind identity verification in the product model — private from the public, not from regulators.
- Naira bank collection has been tested in sandbox only (fake money). Live launch needs licensed partner approval.

## Related

- **Code + on-chain proof:** https://github.com/Rowlandpayz95/rowpadi-confidential-pocket
- **X:** https://x.com/rowpadi

Built by Rowland / Rowlandpayz Exchange Ltd for the BNB Privacy Hackathon (NEAR Intents + Hinkal tracks, one project). Prior work disclosed: prototype began 15 Dec 2026.

Rowpadi. Your money padi. Prove what matters. Keep the rest private.
