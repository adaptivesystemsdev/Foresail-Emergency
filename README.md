<div align="center">

<img src="logo-mark.svg" width="72" alt="Foresail: a boat with a green and a red sail">

# Foresail: the way out

One HTML file that shows everything [Foresail](https://foresail.xyz)'s contracts hold for your wallet, and pays it out.
It needs a public node and your wallet, and nothing of ours.

**[Open it](https://adaptivesystemsdev.github.io/Foresail-Emergency/)** or, better, save [`index.html`](index.html) now and open it from your own disk when you need it.

</div>

> [!NOTE]
> Foresail runs on **Base Sepolia with test money**. This file is for that network until there is a mainnet version.

## What it does

1. Finds your stakes in the current contracts. Earlier ones have files of their own that never change: [v12](https://adaptivesystemsdev.github.io/Foresail-Emergency/v12a.html), [v11, second pair](https://adaptivesystemsdev.github.io/Foresail-Emergency/v11b.html), [v11, first pair](https://adaptivesystemsdev.github.io/Foresail-Emergency/v11a.html), [v10](https://adaptivesystemsdev.github.io/Foresail-Emergency/v10.html), [v9](https://adaptivesystemsdev.github.io/Foresail-Emergency/v9.html), [v5 to v8](https://adaptivesystemsdev.github.io/Foresail-Emergency/v8.html), [v3 and v4](https://adaptivesystemsdev.github.io/Foresail-Emergency/v4.html).
2. **Pay me out** collects every win and refund.
3. If a market is over and nobody has brought its result, **Bring the result** finds the deciding price, settles the market and pays you, in one transaction. The contract checks it itself.
4. No wallet in this browser? Type your address and you get the transaction to send from any other wallet.

If there was no fresh price when a market ended, it gets no result, and everybody can take their stake back three days later. In a race only the boat without a fresh price drops out: its backers are refunded and the others race on. The first boat home that somebody backed wins, and a gift in the chest is paid on top. A running market cannot be left early.

## What it never does

It never asks for a recovery phrase or a private key. Payouts go to the wallet that staked, never to an address typed into this page.
The page may talk to three public nodes only; its content policy blocks everything else.

## Contracts on Base Sepolia

| | Markets | Regatta |
|---|---|---|
| **v14** (now) | [`0x0304Cd7265a058fD8501A0F57d5580B60B213C64`](https://sepolia.basescan.org/address/0x0304Cd7265a058fD8501A0F57d5580B60B213C64) | [`0xc89d495FA60aEA46A998E808e7Ee8D1A7458f528`](https://sepolia.basescan.org/address/0xc89d495FA60aEA46A998E808e7Ee8D1A7458f528) |
| v13, of one evening, no file: what is left in it is paid out once a day until 5 January 2027 | [`0xa76cf688820cb95Ac5219E4cF8110f55d56C4e4a`](https://sepolia.basescan.org/address/0xa76cf688820cb95Ac5219E4cF8110f55d56C4e4a) | [`0x9A35A621018c3663c117ceF38CeBB79660E76942`](https://sepolia.basescan.org/address/0x9A35A621018c3663c117ceF38CeBB79660E76942) |
| v12, in [`v12a.html`](v12a.html) | [`0xB3E1c647aA615821018DB6d616c0F8b9A4207597`](https://sepolia.basescan.org/address/0xB3E1c647aA615821018DB6d616c0F8b9A4207597) | [`0xf41c3fdD9C2Cf7610a1817A773ac60fa03F72bfa`](https://sepolia.basescan.org/address/0xf41c3fdD9C2Cf7610a1817A773ac60fa03F72bfa) |
| v11, second pair, in [`v11b.html`](v11b.html) | [`0x9fDB1E06B98C58C8C9a0e7dB3eBF56989C58d17A`](https://sepolia.basescan.org/address/0x9fDB1E06B98C58C8C9a0e7dB3eBF56989C58d17A) | [`0xcB5BA1598380d8FeD591BEf0fbfe976C5dbb58e2`](https://sepolia.basescan.org/address/0xcB5BA1598380d8FeD591BEf0fbfe976C5dbb58e2) |
| v11 of 24 December, first pair, in [`v11a.html`](v11a.html) | [`0xfAD74E6aDa0B7c14c0b0F756C53c802b89a6062c`](https://sepolia.basescan.org/address/0xfAD74E6aDa0B7c14c0b0F756C53c802b89a6062c) | [`0xc491d45bf6c024139EC0d6d78eb556d883269D81`](https://sepolia.basescan.org/address/0xc491d45bf6c024139EC0d6d78eb556d883269D81) |
| v10, in [`v10.html`](v10.html) | [`0xA220E2495F579400700c3be34AAc7b55bd8750f2`](https://sepolia.basescan.org/address/0xA220E2495F579400700c3be34AAc7b55bd8750f2) | [`0x3CAF6F4376935291227fc7C1c54125E0d8298Bbc`](https://sepolia.basescan.org/address/0x3CAF6F4376935291227fc7C1c54125E0d8298Bbc) |
| v9, in [`v9.html`](v9.html) | [`0x2C9fBf091a61c74764A59811819B21619060d4b1`](https://sepolia.basescan.org/address/0x2C9fBf091a61c74764A59811819B21619060d4b1) | [`0xD808050101F3b34397ffC2F6b75d471c95B7Acf4`](https://sepolia.basescan.org/address/0xD808050101F3b34397ffC2F6b75d471c95B7Acf4) |
| v8, in [`v8.html`](v8.html) | [`0xF544e78631C47cf577DC7C2575016C80D6925F75`](https://sepolia.basescan.org/address/0xF544e78631C47cf577DC7C2575016C80D6925F75) | [`0x73A3E3805bE48e556bB516383370633A4aE202fA`](https://sepolia.basescan.org/address/0x73A3E3805bE48e556bB516383370633A4aE202fA) |
| v7, in [`v8.html`](v8.html) | [`0x3004750a9bf0e30BA4591B2992673202Faa055E1`](https://sepolia.basescan.org/address/0x3004750a9bf0e30BA4591B2992673202Faa055E1) | [`0x1AC9d11C7d8857c9431705B1A68539d791b98580`](https://sepolia.basescan.org/address/0x1AC9d11C7d8857c9431705B1A68539d791b98580) |
| v6, in [`v8.html`](v8.html) | [`0xe6Fc42316C5cC5AeDBc57e6038020Bd4B1959e41`](https://sepolia.basescan.org/address/0xe6Fc42316C5cC5AeDBc57e6038020Bd4B1959e41) | [`0x3116E6437f65A9Fb53296A93Bf27ef426028c524`](https://sepolia.basescan.org/address/0x3116E6437f65A9Fb53296A93Bf27ef426028c524) |
| v5, in [`v8.html`](v8.html) | [`0x11F6Dd68De50997f12089D74F325D8e19F022Ad5`](https://sepolia.basescan.org/address/0x11F6Dd68De50997f12089D74F325D8e19F022Ad5) | [`0x9cFeEC33081f43Ff2552140611465b7c5D73D6aa`](https://sepolia.basescan.org/address/0x9cFeEC33081f43Ff2552140611465b7c5D73D6aa) |
| v4, in [`v4.html`](v4.html) | [`0xf7A6f9B8802B44F3e9730cbc3579883F0893bD42`](https://sepolia.basescan.org/address/0xf7A6f9B8802B44F3e9730cbc3579883F0893bD42) | [`0xf3134dfAFb097B0a343c83A85df675f7512d9ef8`](https://sepolia.basescan.org/address/0xf3134dfAFb097B0a343c83A85df675f7512d9ef8) |
| v3, in [`v4.html`](v4.html) | [`0xa2c5d6641A189311fA89CafB64fAe5B098Ac0930`](https://sepolia.basescan.org/address/0xa2c5d6641A189311fA89CafB64fAe5B098Ac0930) | [`0xd4E9D9f6E872F2042959dcAa147B8B24DAe17D61`](https://sepolia.basescan.org/address/0xd4E9D9f6E872F2042959dcAa147B8B24DAe17D61) |

## Without any page

With [Foundry](https://getfoundry.sh), for a settled market (anybody may send it; the money goes to `YOU`):

```sh
cast send 0x0304Cd7265a058fD8501A0F57d5580B60B213C64 "claim(uint256,address)" MARKET_ID YOU \
  --rpc-url https://sepolia.base.org --interactive
```

For a race: the same `claim(uint256,address)` on the Regatta, with the race and your address.

<div align="center"><sub>How Foresail works: <a href="https://github.com/adaptivesystemsdev/Foresail-Docs">Foresail-Docs</a></sub></div>
