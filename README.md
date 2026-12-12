# Christopher Kirstus Camargo

I’m a software developer based in Brazil. I build Android interfaces with **Kotlin** and **Jetpack Compose** and write native components in **Rust**. My main interests are applied cryptography and distributed systems.

Find me on X as [@zharzinSol](https://x.com/zharzinSol).

## Featured project

I maintain [**Lock Wallet**](https://github.com/ChristopherKirstusCamargo/LockWallet), an open-source Solana wallet for Android. It lets people manage their own keys, review transfers, and stake SOL directly from their phones.

[![Lock Wallet screens showing the portfolio, staking, confidential balance, transfers, and wallet unlock](https://raw.githubusercontent.com/ChristopherKirstusCamargo/LockWallet/main/docs/assets/social-preview.png)](https://github.com/ChristopherKirstusCamargo/LockWallet)

### From review to signature

Lock Wallet decodes the transaction on the device and shows the recipient, amount, and fees before you approve a transfer. Before signing, it compares the hash of the transaction message with the one recorded during review. If the message has changed, the wallet refuses to sign.

[Architecture](https://github.com/ChristopherKirstusCamargo/LockWallet/blob/main/docs/architecture.md) · [Design decisions](https://github.com/ChristopherKirstusCamargo/LockWallet/tree/main/docs/adr) · [Threat model](https://github.com/ChristopherKirstusCamargo/LockWallet/blob/main/docs/threat-model.md) · [Testing methodology](https://github.com/ChristopherKirstusCamargo/LockWallet/blob/main/docs/verification/methodology.md)
