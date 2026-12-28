# Rollcore app — MVP technical requirements

The browser app lets creators publish playable games, houses post offers, and players settle rounds using simulated credits. See the [product decisions](../PRODUCT.md#appendix--product-decisions) and [contract requirements](../contracts/TECHNICAL.md).

## Dependencies and references

- **UI components.** Build all app UI components on [Base UI](https://base-ui.com/llms.txt).
- **Scene rendering.** Use PixiJS for game scenes. Refer to the [PixiJS 3D skill](https://github.com/pixijs/pixijs-skills/blob/main/skills/pixijs-3d/SKILL.md) for 3D effects.
- **Cloudflare integration.** Refer to the [Cloudflare Workers guide for React](https://developers.cloudflare.com/workers/framework-guides/web-apps/react/) for React and Vite integration with Workers.
- **EVM client.** Use [viem](https://viem.sh/llms.txt) for contract reads, wallet transactions, and event subscriptions.
- **LLM calls.** Make every LLM call server-side using the [AI SDK](https://ai-sdk.dev/docs/introduction) through [OpenRouter](https://openrouter.ai/) with Muse Ember 1.1.

## Runtime and creation

- Build the app with React, TypeScript, and Vite. Host the static client on Cloudflare Pages and render uploaded 3D scenes with PixiJS.
- Send prompts and revisions through a server endpoint that keeps model credentials out of the browser. Generate a structured rules manifest, scene code, and assets for Coinflip, Roulette, Mines, Crossy Road, or Crash.
- Validate the manifest against the supported actions, probability bounds, and payout limits for its archetype. Show actionable errors and preserve the last playable preview when generation fails.
- Preview, publish, and remix using the same runtime. Store each published bundle under an immutable version ID with its rules hash, scene and asset references, creator address, and optional parent version. Give each version a shareable URL.

## Scene isolation

Run generated code in a sandboxed frame on an isolated origin. Pass public game state to the scene and accept only validated action requests. Keep secrets, wallet access, balance displays, wager confirmation, and cash-out controls in the host app. A scene failure must leave the player able to finish or recover the round.

## House and player flows

- Allow any connected account to post a game version with wager limits and available backing. List open offers by game and house. Show simulated balances, applicable edge, creator fee, and possible payouts before matching.
- Use the contract ABI and events to track offers and rounds. Persist each party’s unrevealed secrets locally before submitting commitments. Recover the current phase, next action, and deadline after refresh. Warn users when a required secret is unavailable.
- Show pending, confirmed, rejected, and timed-out actions. Derive final balances and results from confirmed contract state. Provide a round receipt with the version, actions, revealed inputs, outcome, and payout.

## Acceptance

Run `bun run lint` and `bun run build`. Test prompt-to-publish and remix flows, a malformed scene, and two-account play on a local EVM or testnet. Verify that refresh, duplicate clicks, and scene failure cannot duplicate a wager or change a result.

## Appendix — Prototype

The code in this directory tests creation, rendering, and wagering as a consumer product. It runs locally with no contracts, wallet, or Cloudflare services.

- **Game format.** A game is a rules manifest plus scene code. Creators and the LLM set odds only. `shared/game.ts` derives every multiplier from them, so a manifest cannot misprice a game. The server and the studio's test table share this engine.
- **Scene contract.** Scene code is a function body that returns `onState` and `onTick`. `server/prompt.ts` documents it for the model, using the starter games in `server/seeds` as examples. `src/scene/runtime.js` runs it in an `allow-scripts` iframe with no access to the host page. Results reach the bet slip only after the scene finishes animating, or after a timeout if it fails.
- **3D scenes.** `src/scene/space.js` wraps `@pixi/3d` in a small toolkit: shapes that take one options object, a gliding camera, sky and light, particles. The model writes against the toolkit and not the library. Flat PixiJS drawing still works as an overlay. `bun run build:scene` bundles the runtime into `public/scene-runtime.js`, because a sandboxed frame cannot load modules.
- **Generation.** `POST /api/generate` streams from `meta/muse-ember-1.1`, validates the manifest, and saves the result. Scene errors appear in the studio with a button that sends them back to the model.
- **Persistence.** A Bun server stores games, players, and rounds in SQLite. The five starter games are refreshed from `server/seeds` at each start. Every other generation or edit is a new row that points to its parent, which provides history, undo, and remix lineage. Publishing replaces the creator's earlier version in the arcade.
- **Randomness.** The server commits to one secret per round before the bet and derives each step's roll from both parties' secrets. It does not yet publish a separate secret per step.
- **Assumptions to revisit.** The creator fee is 0.50% of each wager, taken from payouts with the house edge. Rollcore is the only house, so there are no offers or bankrolls. Players are a random name kept in the browser, with no authentication.
