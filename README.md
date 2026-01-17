***# Token Vault – Anchor (Rust)***



***## Contract Summary***

***A simple Token Vault smart contract built using Anchor on Solana.***

***Anyone can deposit SPL tokens, but only the vault owner can withdraw.***



***Built for \*\*Build \& Learn Week\*\*.***



***## What the Contract Does***

***- Initializes a vault using a PDA***

***- Accepts SPL token deposits from any user***

***- Allows only the owner to withdraw tokens***

***- Tracks total deposited tokens***



***## State \& Flow***

***1. Owner initializes the vault***

***2. Users deposit tokens***

***3. Vault updates its internal state***

***4. Owner withdraws tokens***



***## Security Checks***

***- PDA-based authority***

***- Owner-only withdrawal***

***- Checked arithmetic***

***- Input validation***



***## Known Limitations***

***- No per-user balance tracking***

***- Single owner model***

***- No close vault instruction***



