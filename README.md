<!-- ───────────────────────── HEADER ───────────────────────── -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2b2633,50:8e2a30,100:e54b4b&height=200&section=header&text=JirkaMaster9&fontSize=64&fontColor=e8e1d4&fontAlignY=38&desc=lazy%20%C2%B7%20stupid%20%C2%B7%20wierd%20%C2%B7%20ships%20anyway&descAlignY=58&descSize=18&animation=fadeIn" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/JirkaMaster9">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&duration=2600&pause=900&color=E54B4B&center=true&vCenter=true&width=620&lines=building+crystal+PvP+logic+tick+by+tick;making+slimes+throw+fireballs+in+Godot;one+rotation+per+tick.+no+exceptions.;89+cards%2C+60+hats%2C+0+regrets" alt="typing" />
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=JirkaMaster9&style=flat-square&color=e54b4b&label=profile+views" />
  <img src="https://img.shields.io/github/followers/JirkaMaster9?style=flat-square&color=2b2633&labelColor=e54b4b" />
  <img src="https://img.shields.io/badge/status-locked%20in-e54b4b?style=flat-square&labelColor=2b2633" />
</p>

---

### 👾 about me

```java
public class Jirka extends Human {
    String[] building = { "Meteor addons", "Godot games", "texture packs" };
    String   brain    = "half crystal PvP, half slime";
    String   bio      = "lazy stupid wierd (not gay)";
    boolean  sleeps() { return false; }
}
```

---

### 🎲 your slime for this visit

<p align="center">
  <a href="https://github.com/JirkaMaster9">
    <img src="https://jirka-slime-eight.vercel.app/api/slime" width="480" alt="a random slime from Magic Slime" />
  </a>
  <br/>
  <sub>drawn live from the game's own hat, face and pattern files · 20 colors × 60 hats × 50 faces × 35 patterns × 17 hat colors ≈ <b>35.7 million</b> slimes</sub>
</p>

---

### 🔨 currently cooking

<table>
<tr>
<td width="50%" valign="top">

<p align="center"><img src="assets/slime-icon.png" width="110" /></p>

<h3 align="center">🧪 Magic Slime</h3>
<p align="center"><i>Draft cards. Build spells. Bonk your friends.</i></p>

A 2D arena brawler where you play a slime in a wizard hat. Between rounds you **draft cards** and chain them into your own spells. The **spell compiler** reads them as main cards, mods, forks and alternates, then checks mana and cooldown.

- 🃏 **89 cards** · 🗺️ **24 maps** · 🎨 **24 themes**
- 🎩 **60 hats** · 👀 **50 faces** · 🌀 **35 patterns**
- 📡 **LAN multiplayer**: 1v1, 2v2, FFA, up to 4 phones on one Wi-Fi
- 🤖 bots fill empty seats · 📱 Android APK
- 📄 every card, map and hat is a plain text file, so new content needs no code
- ✅ 18 headless test scenes

<p align="center">
  <img src="https://img.shields.io/badge/Godot_4.7-478CBF?style=for-the-badge&logo=godotengine&logoColor=white" />
  <img src="https://img.shields.io/badge/GDScript-355570?style=for-the-badge&logo=godotengine&logoColor=white" />
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" />
</p>
<p align="center"><sub>🔒 private for now · ~13.5k lines of GDScript</sub></p>

</td>
<td width="50%" valign="top">

<p align="center"><img src="https://img.shields.io/badge/%E2%9A%94%EF%B8%8F-1.21.11-e54b4b?style=for-the-badge&labelColor=2b2633" height="40" /></p>

<h3 align="center">💎 CPvP.cc Addon</h3>
<p align="center"><i>A Meteor Client addon built for crystalpvp.cc.</i></p>

A crystal PvP addon built on its own **core**, so every module shares one swap, place and rotate system. Modules don't fight over the player.

- 🎯 **Rotate arbiter**: one look per tick, shared by priority
- 🧱 **PlaceManager**: priority queue, blocks per tick, strict dir, airplace
- 🔁 **SwapManager**: Normal / Silent / InvSwitch
- 🏃 **MoveFix** + **PacketBalance** so rotations don't flag
- ⛏️ **MineMath** works out break speed the way the server does
- 🧩 14 modules: Auto Crystal+, Surround+, Auto Mine+, Kill Aura+, Self Trap+, Hole Fill+…
- 🔬 Server Probe & Mine Probe for testing what the server accepts

<p align="center">
  <img src="https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Fabric-DBD0B4?style=for-the-badge&logo=modrinth&logoColor=black" />
  <img src="https://img.shields.io/badge/Meteor-7B2CBF?style=for-the-badge&logo=meteor&logoColor=white" />
</p>
<p align="center"><sub>🔒 private for now · ~11.5k lines of Java · 10 mixins</sub></p>

</td>
</tr>
</table>

<p align="center">
  <img src="assets/slime-hats.png" width="92%" />
  <br/>
  <sub><i>yes, every one of these is a different hat. yes, I needed all of them.</i></sub>
</p>

<details>
<summary><b>🧠 how a spell compiles</b> (click)</summary>
<br/>

```mermaid
flowchart LR
    A["🃏 card list"] --> B{"main card?"}
    B -- yes --> C["new stage<br/>cast where the last one lands"]
    B -- mod --> D["stack onto the main card before it"]
    B -- fork --> E["split into 2 paths<br/>that fire together"]
    B -- alternate --> F["2 paths, taking turns"]
    C & D & E & F --> G{"≤ 12 cards<br/>≤ 100 mana?"}
    G -- ✅ --> H["🔥 spell"]
    G -- ❌ --> I["error at card #n"]
```

</details>

<details>
<summary><b>🧩 how the addon's core fits together</b> (click)</summary>
<br/>

```mermaid
flowchart LR
    subgraph MODS["modules (priority)"]
        S["Surround+ 100"]
        ST["Self Trap+ 95"]
        AM["Auto Mine+ 90"]
        AC["Auto Crystal+ 80"]
        KA["Kill Aura+ 70"]
    end
    subgraph CORE["core"]
        PM["PlaceManager"]
        SW["SwapManager"]
        R["Rotate arbiter"]
        MF["MoveFix"]
        PB["PacketBalance"]
    end
    S & ST --> PM
    AM & AC & KA --> R
    PM --> SW & R
    R --> MF & PB
```

</details>

---

### 📦 also on here

| repo | what |
|---|---|
| [**meteor-master-addon**](https://github.com/JirkaMaster9/meteor-master-addon) ⭐ | Meteor Client addon (Java) |
| [**MCtexturePack**](https://github.com/JirkaMaster9/MCtexturePack) | my personal MC texture pack, with GLSL shaders |
| [**test-efly**](https://github.com/JirkaMaster9/test-efly) | efly testing (Java) |
| [**JirkaMaster9.github.io**](https://github.com/JirkaMaster9/JirkaMaster9.github.io) | my site |

---

### 🛠️ stuff I use

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=java,gradle,godot,html,css,js,git,github,linux,idea,vscode&perline=11" />
  </a>
</p>

---

### 📊 numbers

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=JirkaMaster9&hide_border=true&background=2b2633&ring=e54b4b&fire=e54b4b&currStreakNum=e8e1d4&sideNums=e8e1d4&currStreakLabel=e54b4b&sideLabels=e8e1d4&dates=8d8a96&stroke=4b4857" width="95%" />
</p>

<p align="center">
  <img src="profile-summary-card-output/github_dark/0-profile-details.svg" width="95%" />
</p>
<p align="center">
  <img src="profile-summary-card-output/github_dark/1-repos-per-language.svg" width="46%" />
  <img src="profile-summary-card-output/github_dark/3-stats.svg" width="46%" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/JirkaMaster9/JirkaMaster9/output/snake-dark.svg" width="95%" alt="snake eating my contributions" />
</p>

---

<p align="center">
  <img src="assets/slime-icon.png" width="40" /><br/>
  <sub>if you read this far, go touch grass for me. I can't, I'm compiling.</sub>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:e54b4b,50:8e2a30,100:2b2633&height=110&section=footer" width="100%" />
