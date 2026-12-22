<p align="center">
  <a href="https://rerig.app"><img src="images/rerig.svg" width="88" height="88" alt="ReRig"></a>
</p>
<h1 align="center">ReRig</h1>
<p align="center"><b>Give your spare phone a world of its own.</b><br>ReRig turns an Android phone into a Minecraft server for you and your friends.<br>A community project, on its way to open source.</p>
<p align="center">
  <a href="https://rerig.app">Website</a> ·
  <a href="#where-it-stands">Where it stands</a> ·
  <a href="#the-plan">The plan</a> ·
  <a href="#open-source">Open source</a> ·
  <a href="#get-involved">Get involved</a>
</p>

<p align="center"><img src="images/quiet-valley.webp" alt="Illustration of a block world: a bridge over a river between dark green trees"></p>

## Why

A server for a few friends usually means a monthly bill, or a computer that has to stay on. Meanwhile, plenty of phones that still work fine lie in a drawer.

A phone has a processor, memory, storage and a battery for when the power goes out. ReRig puts that to use: the phone runs the world, and you look after it from your browser.

ReRig isn’t built to make money. It’s built because it’s fun, because old hardware deserves a second life, and to give something back to the community whose tools it stands on.

## How it works

1. **Connect the phone.** Install the ReRig app on a phone you no longer carry. It shows a code, and you type it in at rerig.app.
2. **Start a world.** Make one on the phone or on the website. Start and stop it from either.
3. **Send the address.** Every world gets its own, such as `workshop.luna.rerig.app`. Friends type it into Minecraft.

```mermaid
flowchart LR
  F["Friends in Minecraft"] --> R["rerig.app"]
  B["You, in your browser"] --> R
  R <--> P["ReRig app on your phone<br>runs the world and keeps its files"]
```

The phone only makes outgoing connections, so there is no router to set up. World files stay on the phone. rerig.app passes them through when you ask for them and doesn't store them.

<p align="center"><img src="images/landing-app.webp" width="760" alt="The ReRig website: a running world with its picture, address, players and tick rate"></p>
<p align="center"><sub>The website with sample data, not a real server.</sub></p>

## Where it stands

ReRig is an early proof of concept. Expect rough edges, and keep a copy of worlds you care about.

| | |
| --- | --- |
| **Works** | Running a real Minecraft Java world on a phone, Vanilla or Paper · connecting a phone to an account · start, stop and status from the browser · world settings · backups in the app |
| **In testing** | Friends joining from anywhere · files, console, backups and Modrinth add-ons on the website |
| **Being built** | A map of the world on the website |

## The plan

1. **Make it dependable.** Try everything above on real phones, over Wi-Fi and mobile data, and find out how long different phones run well.
2. **Make it easy.** From an old phone to a friend joining, without needing to know how a server works.
3. **Open it up.** Clean up and harden the code, publish it, and let more people sign up.

There are no dates yet. The [website](https://rerig.app) shows what works today.

## The parts

| | |
| --- | --- |
| **Android app** | Runs the Minecraft server on the phone and holds the worlds. Plain Java. |
| **Website and server** | Everything at rerig.app: accounts, the pages for your worlds, the API, and the relay that lets friends reach a phone. Node.js and SQLite. |

## Open source

The plan is to publish both parts, so that anyone can read how ReRig works, change it, and run their own. The repositories are still private while the basics settle. The license isn’t chosen yet, and there is no date.

ReRig builds on the work of others, among them [Paper](https://papermc.io), [Modrinth](https://modrinth.com), [Node.js](https://nodejs.org) and [SQLite](https://sqlite.org). Thank you.

## Get involved

Pull requests have to wait until the code is public. Until then, these help:

- **Ideas and questions.** What would you want from a server on your old phone?
- **Phones.** Tell us which model is lying in your drawer, so we know what to test on.
- **Problems.** If something on [rerig.app](https://rerig.app) is broken or confusing, say so.

Write to [contact@rerig.app](mailto:contact@rerig.app).

---

<sub>ReRig is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft. The pictures are illustrations.</sub>
