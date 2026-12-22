# Mycellios on AntSeed

Try [a short code review with Muse](https://github.com/Mycellios/mycellios/blob/main/docs/DEVELOPMENT.md#free-code-review), [Spanish speech or transcription](https://github.com/Mycellios/mycellios/blob/main/docs/DEVELOPMENT.md#try-spanish-speech-and-transcription-through-antseed) before deciding whether a larger quota would help. You can use the base allowance without staking. Check the live price first. Use public data only. Muse runs on rented hardware in China and Mycellios retains responses for settlement and replay.

[Check the seller on Antscan](https://antscan.co/account/0x5bebb66821636713c01d59c74b59370f7c9ea1c9) · [Live allowance data](https://antscan.co/api/free-tier?seller=0x5bebb66821636713c01d59c74b59370f7c9ea1c9) · [Mycellios on GitHub](https://github.com/Mycellios/mycellios)

## How much free access do I get?

The allowance is shared across `muse-glimmer-1.5-free`, `mycellios-kokoro-free` and `mycellios-whisper-base-free`. Paid Muse, Kokoro and Kitten are separate offers. The seller's published limits on 22 December 2026 are shown below. Check the live terms before making any decision.

| Active power in the Mycellios pool | Requests per rolling 24 hours | Example at activation |
| --- | ---: | --- |
| Below 52 | 10 per buyer address, 30 per IP | No stake needed |
| 52 to under 520 | 20 shared by buyers using the same stake | 1 ANTS with 52 weeks remaining |
| 520 or more | 50 shared by buyers using the same stake | 10 ANTS with 52 weeks remaining |

**These are ceilings, not reserved capacity.** Muse Free serves one request at a time with up to 256 output tokens. All users and health checks share a separate cap of 50 attempts per UTC day. Sharing a staking position across buyers shares its allowance.

Power equals ANTS multiplied by the weeks remaining. With a normal lock, 10 ANTS at 52 weeks gives 520 power. The next week it gives 510, so the allowance drops from 50 to 20. A new stake activates next epoch. Allow up to ten more minutes for the seller to refresh.

## How to find the right pool

1. In your own AntSeed Gateway, open the Mycellios provider, select a free model and open the allowance details. Choose **Stake in this seller's pool** to inspect the pool. You can also open **Staking → Sellers**.
2. Check **Mycellios**, agent **46760**, and the seller address `0x5bebb66821636713c01d59c74b59370f7c9ea1c9`. Stop if the details do not match. Never send tokens directly to the seller address.
3. Review the lock period, current activity, fees and withdrawal terms in the official dashboard. Only confirm if you accept the risks. If your buyer uses a different wallet, see [Share free tier](https://antseed.com/docs/staked-free-tier/#share-stake-with-a-buyer).

**Risks.** ANTS can lose value. Rewards depend on eligible activity and are not guaranteed. Early withdrawal can cost 5% to 50% of the principal under the current Base rules. Max lock keeps power constant but disabling it starts a fresh 104-week countdown. Review [staking](https://antseed.com/docs/provide/staking/) and [reward and exit rules](https://antseed.com/docs/recognized-usage/) first.

## Verify ownership

[antseed.json](antseed.json) binds this GitHub account to the public seller peer ID under [AntSeed's verification protocol](https://antseed.com/docs/provide/verified-identity/). No wallet connection is required to verify it.
