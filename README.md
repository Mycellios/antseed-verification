# Mycellios on AntSeed

Use **Muse Glimmer 1.5** to review a public code change or **Kitten TTS 2 Mini** to turn a short message into a WAV file in one of 16 languages. Both examples select Mycellios directly. [Check the seller on Antscan](https://antscan.co/account/0x5bebb66821636713c01d59c74b59370f7c9ea1c9) · [Mycellios on GitHub](https://github.com/Mycellios/mycellios)

[Review code](#review-a-change-with-muse) · [Create a voice clip](#make-a-multilingual-voice-clip-with-kitten) · [Try Spanish speech for free](#free-access-and-staking)

## Check availability and cost

Use your local [AntSeed buyer](https://antseed.com/docs/api/routing/) with a spending limit. The following catalog requests do not run inference. Look for the exact peer and check its health, capabilities and current price. If the peer is absent or unhealthy, stop. A pinned request cannot fall back to a different seller.

```sh
peer=5bebb66821636713c01d59c74b59370f7c9ea1c9
for model in muse-glimmer-1.5 kitten-tts-2-mini mycellios-kokoro-free mycellios-kokoro-es; do
  curl -fsS "http://127.0.0.1:8377/v1/models/$model" |
    jq --arg peer "$peer" '.peers[] | select(.peerId == $peer) | {serviceId, health, inputUsdPerMillion, outputUsdPerMillion, capabilities}'
done
```

To reuse the same seller in an OpenAI-compatible client, set the base URL to `http://127.0.0.1:8377/v1` and copy the entire `peerId@model` value from the example. Keep your buyer’s spending and security settings in place. If a request fails, check availability and your receipt history before resubmitting.

Each Muse or Kitten example below sends **one paid request**. Use public data only. Muse runs on rented hardware in China. Mycellios retains responses for settlement and replay.

## Review a change with Muse

The configured context window is 131,072 tokens, with up to 2,048 output tokens. Check the live limits above. At $0.12 per million input tokens and $0.48 per million output tokens, a review with 20,000 input and 1,000 output tokens costs about $0.00288 before network fees.

```sh
curl -fsS http://127.0.0.1:8377/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "5bebb66821636713c01d59c74b59370f7c9ea1c9@muse-glimmer-1.5",
    "messages": [{"role":"user","content":"Review this JavaScript change from limit = input ?? 10 to limit = input || 10. Which valid numeric value changes behavior? Give one regression test."}],
    "max_tokens": 512, "stream": false
  }' | jq -er '.choices[0].message.content // error("No review returned")'
```

## Make a multilingual voice clip with Kitten

At $0.30 per million input tokens, 100 Kitten input tokens cost $0.00003 before network fees. There is no output token charge.

Listen to [English](https://raw.githubusercontent.com/Mycellios/mycellios/main/assets/readme/kitten/en.wav), [Spanish](https://raw.githubusercontent.com/Mycellios/mycellios/main/assets/readme/kitten/es.wav) or [Japanese](https://raw.githubusercontent.com/Mycellios/mycellios/main/assets/readme/kitten/ja.wav) samples before spending anything. For the paid example, use a fresh directory with curl and Python 3. Keep the text under 300 characters. Change the language prefix and the text together.

```sh
curl -fsS http://127.0.0.1:8377/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "5bebb66821636713c01d59c74b59370f7c9ea1c9@kitten-tts-2-mini",
    "messages": [{"role":"user","content":"[fr] Votre commande est prête."}],
    "max_tokens": 1, "stream": false
  }' > kitten.json &&
python3 - <<'PY'
import base64, hashlib, json
with open("kitten.json", encoding="utf-8") as response:
    speech = json.loads(json.load(response)["choices"][0]["message"]["content"])
audio = speech["audio"]
wav = base64.b64decode(audio["data"], validate=True)
if (speech["schema"] != "mycellios-speech/1" or audio["format"] != "wav"
        or len(wav) > 1048576 or hashlib.sha256(wav).hexdigest() != audio["sha256"]):
    raise ValueError("Unexpected audio response")
with open("kitten.wav", "xb") as output:
    output.write(wav)
PY
```

Supported prefixes are `en`, `de`, `es`, `it`, `pt`, `ru`, `hi`, `fr`, `da`, `fi`, `ja`, `ko`, `nl`, `sv`, `sw` and `tr`.

## Free access and staking

[Try a Spanish WAV with Kokoro Free](https://github.com/Mycellios/mycellios/blob/main/docs/DEVELOPMENT.md#try-spanish-speech-through-antseed) before deciding whether to pay. The free example never switches to a paid service. For more clips with the same voice, check the price and explicitly select `5bebb66821636713c01d59c74b59370f7c9ea1c9@mycellios-kokoro-es`.

The base allowance is **2 requests per buyer address and 6 per IP** in a rolling 24-hour window. The Mycellios pool offers 4 requests at 52 active power and 10 at 520. Buyers sharing one stake share its quota. Power falls as the remaining lock gets shorter. [How AntSeed calculates the allowance](https://antseed.com/docs/staked-free-tier/).

Paid calls do not require staking. Free offers can change independently. Check the [live allowance](https://antscan.co/api/free-tier?seller=0x5bebb66821636713c01d59c74b59370f7c9ea1c9) and the current catalog before considering a stake. A stake does not guarantee service availability.

## How to find the right pool

1. In your own AntSeed Gateway, open the Mycellios provider, select a free model and open the allowance details. Choose **Stake in this seller's pool** to inspect the pool. You can also open **Staking → Sellers**.
2. Check **Mycellios**, agent **46760**, and the seller address `0x5bebb66821636713c01d59c74b59370f7c9ea1c9`. Stop if the details do not match. Never send tokens directly to the seller address.
3. Review the lock period, current activity, fees and withdrawal terms in the official dashboard. Only confirm if you accept the risks. If your buyer uses a different wallet, see [Share free tier](https://antseed.com/docs/staked-free-tier/#share-stake-with-a-buyer).

**Risks.** ANTS can lose value. Rewards depend on eligible activity and are not guaranteed. Early withdrawal can cost 5% to 50% of the principal under the current Base rules. Max lock keeps power constant but disabling it starts a fresh 104-week countdown. Review [staking](https://antseed.com/docs/provide/staking/) and [reward and exit rules](https://antseed.com/docs/recognized-usage/) first.

## Verify ownership

[antseed.json](antseed.json) binds this GitHub account to the public seller peer ID under [AntSeed's verification protocol](https://antseed.com/docs/provide/verified-identity/). No wallet connection is required to verify it.
