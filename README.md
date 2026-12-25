# Zachary Yandell

I teach AI agents to build software inside a closed-source game engine, and I design the harness that makes them prove it works. I am a Computer Science student at the University of North Texas.

Looking for an AI or software engineering internship in 2027, in Denton, Dallas–Fort Worth or remote.

Contact: [LinkedIn](https://www.linkedin.com/in/zachary-yandell-44167928a)

<a href="https://github.com/Ally-for-Hire/smarter-suspension"><img src="https://raw.githubusercontent.com/Ally-for-Hire/smarter-suspension/main/docs/images/compare.gif" alt="The same tank on soft, default and firm suspension, going over a bump, through a hard turn and into a hard stop" width="100%"></a>

*Smarter Suspension, built with that harness, previewing one tank on soft, default and firm settings.*

## Selected work

**Agentic engineering harness for Garry's Mod.** Garry's Mod is a sandbox game where players build their own vehicles. Its engine is closed, so how it behaves often has to be measured. I turned years of hands-on experience with it into a searchable knowledge base, working rules and tools for AI coding agents. The knowledge base is private, but you can see the loop at work in my public projects:

1. Agents test offline first, in seconds, against a stand-in for the game engine.
2. Then they run experiments on automated dedicated servers, which [report back as structured data](https://github.com/Ally-for-Hire/total-warfare-legacy/blob/master/dev/docs/LIVE.md).
3. They work to a standard: [never guess an API, and label claims verified or unverified](https://github.com/Ally-for-Hire/total-warfare-legacy/blob/master/CLAUDE.md). A second agent often reviews the work.

**[Smarter Suspension](https://github.com/Ally-for-Hire/smarter-suspension)** designs a suspension for any vehicle a player invents. It test-drives several hundred designs in its own simulator, then builds the steadiest. It has more than 250 [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3849234832) subscribers.

- Cut hull rotation 31 to 45% on three of four test vehicles.
- Across 73 recorded server runs, the simulator picked the steadier of two designs 88% of the time.
- 18 offline test suites gate every release, and [18 physics experiments](https://github.com/Ally-for-Hire/smarter-suspension/blob/main/docs/DEVELOPMENT.md) run inside the game.

**[Armored Combat Extended](https://github.com/ACE-Project-Team/ArmoredCombatExtended)** is a multiplayer vehicle combat simulation with about 5,800 [Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3333669763) subscribers. I joined the team in 2026 and was its top contributor that year, with [51 merged pull requests](https://github.com/ACE-Project-Team/ArmoredCombatExtended/pulls?q=is%3Apr+is%3Amerged+author%3AAlly-for-Hire) in all. I have also merged 19 by other developers. Where to start:

- Debugging: [#272](https://github.com/ACE-Project-Team/ArmoredCombatExtended/pull/272) traced a load-order bug that broke an entire scripting API. [#276](https://github.com/ACE-Project-Team/ArmoredCombatExtended/pull/276) fixed a physics race condition that left copied vehicles with the wrong armor.
- Performance: [#297](https://github.com/ACE-Project-Team/ArmoredCombatExtended/pull/297) processes only live projectiles each tick. [#273](https://github.com/ACE-Project-Team/ArmoredCombatExtended/pull/273) runs costly line-of-sight traces only on targets a sensor could detect.
- CI/CD: [#286](https://github.com/ACE-Project-Team/ArmoredCombatExtended/pull/286) added automated quality checks to every pull request.
- Refactoring: [#307](https://github.com/ACE-Project-Team/ArmoredCombatExtended/pull/307) moved most of the code to one namespace, across 326 files.

I also have [three merged pull requests](https://github.com/ACF-Team/ACF-3/pulls?q=is%3Apr+is%3Amerged+author%3AAlly-for-Hire) in ACF-3, a separate team's addon.

## How I work

I direct AI coding agents (Claude Code and Codex) to write code, and I own the scope, architecture, experiments and acceptance tests. The agents are fast. My job is to build the checks and measurements that prove them right or wrong.

## Education and credentials

- BS in Computer Science, University of North Texas, expected May 2028. GPA 3.63.
- Coursework: algorithms, software engineering and senior capstone.
- [Information Technology Specialist in Java](https://www.credly.com/badges/0be3d978-90f9-4bdb-863d-eba57f510431/public_url), Certiport, May 2024.
- CyberPatriot, a national youth cyber defense competition, 2023-24: Platinum tier, reached the semifinals.

<a href="https://www.credly.com/badges/0be3d978-90f9-4bdb-863d-eba57f510431/public_url"><img src="assets/it-specialist-java.png" alt="IT Specialist, Java badge from Pearson" width="110"></a>
