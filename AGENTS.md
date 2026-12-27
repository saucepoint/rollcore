* Project details [PRODUCT.md](./PRODUCT.md), [contracts/TECHNICAL.md](./contracts/TECHNICAL.md), [app/TECHNICAL.md](./contracts/TECHNICAL.md) form the ground truth on the behaviors of the system. Keep them updated, but concise. All important information should fit within 2-3 pages. Additional information, tradeoffs, and details are reserved for their respective Appendices.
* Check relevant references and perform web search when working with dependencies. Avoid inferring from local code.
* Adhere to occam's razor. Do not be overly concerned about failures, outages, or retries. Build durable systems, pipelines, and avoid defensive programming, try-catch error handling.
* All development happens locally without any online infrastructure dependency.
* Each feature, action, or flow has at most three negative unit tests. Assume happy path works as intended.
* Do not be concerned about backwards compatibility when designing, scoping, or implementing.
* Assume user error is minimal.
