# Rollcore — One-Page Product Doc

Notes:
* Conserve tokens
* Types: Dice roll, interactive multi step, linear payout.
* Crossy road collision
* show thinking / LLM progress
* Always 3D
* Generate multiple versions

## Summary
**Rollcore** is an LLM-native user-generated content (UGC) platform where anyone can design, build, and render provably fair, dice-roll-based minigames—such as **Crash, Crossy Road, Mines, Roulette, and Coinflip**—entirely through natural language. Every generated game is powered under the hood by a standardized probability engine and settled via **pair-wise commit-reveal** smart contracts for fast, trustless randomness.

## Core Product Experience
1. **Purely LLM-Generated Creation Loop**
   - **Design:** Creators describe a game concept, theme, step logic, and risk/reward profile in plain English (e.g., a neon *Crossy Road* lane-hopper, a custom-grid *Mines* variant, or a high-volatility *Crash* curve).
   - **Build:** The LLM synthesizes both the deterministic game rules (odds, state transitions, multiplier tables) and the complete 3D scene code, assets, and animations—no manual coding or editor tooling required.
   - **Render & Remix:** Games render live in the browser for instant playtesting, conversational iteration, and publishing, allowing other creators to fork and remix existing hits.
   - **Earn**: Players pay a small fee to the minigame creator
2. **Unified "Dice-Roll" Game Primitive**
   - Diverse game archetypes—single-shot (*Coinflip*, *Roulette*), multi-step survival (*Mines*, *Crossy Road*), and continuous multiplier curves (*Crash*)—all compile down to standardized random outcomes consumed from a shared RNG interface.
3. **Trustless Pair-Wise Commit-Reveal RNG**
   - Randomness is generated directly between the two counterparties of a round (e.g., player and house/counterparty) without external oracle bottlenecks.
   - Both parties submit cryptographic hash commitments prior to resolution and subsequently reveal their secrets to derive unbiased joint entropy—preventing prediction or manipulation, with timeout enforcement to deter selective withholding.

## Target Users
- **Creators & Remixers:** Prompt-first builders, streamers, and communities launching branded or novel twists on classic probability games in minutes.
- **Players:** Users seeking fast, transparent, arcade-feel minigames with cryptographically verifiable fairness.

## Tech Stack
Rollcore stays lightweight and client-centric:
- **EVM Smart Contracts:** Pair-wise commit-reveal RNG and round settlement.
- **PixiJS:** WebGL rendering runtime, with `@pixi/3d` for 3D, for LLM-generated game scenes.
- **Vite:** Frontend build pipeline and instant preview bundling.
- **Cloudflare Pages:** Global edge hosting and distribution.

## MVP Scope & Success Metrics
- **MVP Scope:** Prompt-to-playable generation covering the five launch archetypes (*Crash, Crossy Road, Mines, Roulette, Coinflip*), live browser rendering, and end-to-end pair-wise commit-reveal settlement on EVM testnet/mainnet.
- **Key Metrics:** Time from initial prompt to published playable game; % of generated games passing deterministic fairness checks on first build; round settlement latency and repeat play rate per UGC title.

## Appendix — Product Decisions

- **Scene generation and rendering.** The LLM generates PixiJS scenes. Once uploaded, the scenes are rendered by the client.
- **Permissionless house participation.** Any user can act as the house by posting games. Players match against games posted by a house.
- **House edge.** The house edge starts at 0.10%. Rollcore token holders can change it.
- **Multi-step randomness.** The house publishes multiple secrets to support randomness across successive steps of a round.
- **MVP balances.** The MVP uses simulated balances.
