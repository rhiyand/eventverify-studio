# EventVerify Studio

A live web app built on the EventVerify Intelligent Contract deployed on GenLayer StudioNet. Every record the app shows is read directly from the blockchain — an event outcome is only stored after independent GenLayer validators fetched the cited page and reproduced the exact same winner, result, date and status under the equivalence principle.

**Live app:** https://adryanryan03-create.github.io/eventverify-studio/

## The contract

### EventVerify — consensus-verified event outcomes
`verify_event(url, event_name)` fetches the cited page and extracts the outcome of the named event: the winner, the result exactly as stated on the page, the event date, and the event status (`completed`, `scheduled`, `cancelled`, or `unclear`). The record is stored on-chain only when every validator reproduces the same outcome. If the page does not state a winner, the record honestly says `NOT_STATED` — the contract records what the source says, never a guess.

- Contract: `0x706490d4aD52F59Ce974D2Fe7856809b8227fdC8`
- Explorer: https://explorer-studio.genlayer.com/address/0x706490d4aD52F59Ce974D2Fe7856809b8227fdC8
- Source: https://github.com/adryanryan03-create/eventverify-genlayer

Seeded record shown by the app: the **2022 FIFA World Cup final** — winner **Argentina**, result "3-3 after extra time, Argentina won 4-2 on penalties", played 18 December 2022, status **completed** — read from the Wikipedia match page and stored by validator consensus.

## How the app works

`index.html` is a dependency-light static page. It uses the official `genlayer-js` client (loaded from a CDN) configured for StudioNet and calls the contract's read methods (`get_event_count` / `get_event`, with string ids) directly from the visitor's browser. There is no backend and no cached or simulated data.

Writes (checking a new event) are done in GenLayer Studio with the deployed contract; the app links there with step-by-step instructions.

## Why it matters

Prediction markets, fantasy games and sports discussions all settle on one question: what actually happened? A bare claim about an outcome is not proof, and pages can be edited after the fact. EventVerify Studio shows the GenLayer answer — a checkable, citable on-chain record of an event's outcome, backed by validator consensus over the cited source's actual content.
