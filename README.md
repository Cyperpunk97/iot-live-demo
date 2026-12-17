# IoT Live Demo

A live classroom demo. Every student's phone becomes a smart thermostat. The host (the owner) sends it commands, an intruder takes it over, and a security service called Houdini kicks the intruder out. Everyone watches it happen on their own screen.

Static site, no build step. Deploy it on Vercel and share the link or the QR code.

## What the class sees

| Phase | What happens | Concept |
| --- | --- | --- |
| 1. Everything works | Host sets the temperature, flashes the lights, requests telemetry. Phones update and buzz. The host's device wall shows every phone with its real round-trip time. | Sensor, network, cloud, app. Publish/subscribe with MQTT. |
| 2. Under attack | The hacker runs a default-login attack, a forced overheat, a botnet recruit and a hand hijack. Every screen turns hazard yellow. | Default credentials, command injection, Mirai-style botnets. |
| 3. Houdini on guard | The host calls Houdini. A top hat and a magic show play on every screen, the intruder is kicked out, and the phones recover. The intruder can sneak back in, but every command is still rejected. | Authentication: devices obey only commands signed by their owner. |
| 4. Check | Three-question live quiz with a leaderboard, then a debrief card. | Recall and discussion. |

The whole interface changes colour with the phase: blue, hazard yellow, green. That includes the projector screen.

### Who is who

- **The host is the owner, not a device.** The wall counts and draws only classmates' phones. Phones show the host as `Owner: name`.
- **The hacker is an intruder.** Joining as the hacker is invisible. At the hacker's first scan or exploit, the host wall raises a red *Intruder detected* strip and a header chip, and every phone shows *Unknown device on the network*. To reveal the hacker the moment they log in, set `REVEAL_INTRUDER_ON_JOIN = true` near the top of the script in `index.html`.
- **Houdini is the security service.** When the host presses *Call Houdini* the intruder vanishes from the wall in a puff, and the hacker's screen says *Kicked out by Houdini*. They can press *Sneak back in*, but Houdini still checks every command for the owner's signature.

### Meet Houdini

Houdini is a top-hat character with a red band and a gold marquee wordmark, drawn in code (no image files). His eyes blink and follow your mouse on the host screen. When the host calls him, he drops in under a spotlight, looks around, winks, pours out gold stars and shows his name. The intruder then sees him on the kick screen, watching them fly away. Houdini explains himself. When the host calls him, a speech bubble walks the whole class through what he is doing, one line at a time: checking the devices, finding the unknown device by name, seeing that its signature is not the owner's, kicking it out, and promising that only signed owner commands get through. The intruder gets their own bubble on the kick screen, the host's activity log repeats each line, and the Houdini card on the host screen keeps a running tally of who he kicked out and how many commands he blocked. Later blocked commands get a one-line explanation on the phones and in the hacker's terminal.

The wordmark uses the Rye font (SIL Open Font License), included in `vendor/fonts/`.

### Made to be fun

Every student gets an emoji avatar from their name (it previews as they type). Tiles pop in on the wall, correct quiz answers fire confetti, and Houdini's entrance has a top hat, sparkles and its own sounds. Everything respects reduced-motion settings.

## Deploy

1. Push this folder to your repository (keep the folder structure: `index.html`, `vault.js`, `vendor/`, `tools/`).
2. Import the repository in Vercel and deploy. No build command.
3. Open the deployed link on the projector, log in as host, and press **QR code**.

The page must be served over **https** (Vercel does this). Browsers only allow signature checks on secure pages.

## Roles and access keys

- **Classmate**: name only, leave the key empty.
- **Host** and **Hacker**: log in with an access key. Open the page on two laptops, one for each.

The keys are **not** stored in the page. `vault.js` holds only encrypted private keys, so reading the source (or this public repository) does not reveal them.

To create new keys:

```bash
node tools/make-vault.mjs                        # random passphrases, printed once
node tools/make-vault.mjs --host sara,omar --hacker blackhat   # your own
```

Commit the new `vault.js`. Keep the printed passphrases private. Use long ones if the repository is public.

## How it stays honest

There are two separate layers, and it helps to keep them apart when you present:

1. **Real security (the stage lock).** Every host and hacker command is signed with ECDSA P-256. Every phone checks the signature before obeying. Forged, replayed and out-of-order packets are rejected, and the host screen counts them. A student cannot take over the demo by reading the source or publishing their own packets.
2. **The story (Houdini).** Without Houdini, devices obey any signed sender, like a device that accepts any login. With Houdini on guard they obey only the owner. This is what the class watches the intruder lose.

The connection to the broker is always TLS. The demo is careful to say so: encryption protects the road, not who is driving.

## If something goes wrong

- **Wi-Fi blocks the demo.** Phones connect to two public MQTT brokers at once (HiveMQ and EMQX), so one being blocked is fine. If both are, share a phone hotspot.
- **Late joiners or a reloaded host.** The latest state is stored on the broker. Anyone who joins mid-demo sees the current state at once.
- **Rehearsing alone.** Use **+5 practice devices** on the host screen. Open the page in another tab as the hacker to try attacks. Tabs in the same browser sync without the internet.
- **Leftover state from a rehearsal.** Press **Reset demo** before class, or use a fresh room code.
- **iPhones do not vibrate.** Safari does not support the vibration API. They still get the screen effects and sound. Sound can be muted with the button in the top bar.
- **Use your own broker.** Add `?broker=wss://your-broker:port/mqtt` to the link.

## Files

```
index.html          the whole app (HTML, CSS, JavaScript)
vault.js            public keys and encrypted private keys
vendor/             MQTT.js, QR generator and fonts (including Rye), so nothing depends on a CDN
tools/make-vault.mjs  creates a new vault.js
vercel.json         static hosting settings
```

## Known limits

- Phones and brokers are public infrastructure. Nothing secret should be sent through them. This demo sends only names and thermostat commands.
- Quiz answers and raise-hand signals are not signed. A determined student could spoof them. The demo commands cannot be spoofed.
- A replayed signed command is rejected by every phone that has seen the host's newer commands.
- A student could re-publish an older signed state snapshot to the broker. Phones already in the room ignore it, but someone who joins in that moment sees the old state until the host's next command.
