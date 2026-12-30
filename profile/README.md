<p align="center"><a href="https://unisportx-web.vercel.app/"><img src="https://raw.githubusercontent.com/UniSportX/.github/main/profile/assets/profile.svg" width="100%" alt="UniSportX · 🏐 Team Fusion 5 · UniSportX"></a></p>

<p align="center"><img src="https://raw.githubusercontent.com/UniSportX/.github/main/profile/assets/avatar.png" width="94" alt="UniSportX volleyball logo"></p>
<h1 align="center">🏐 Team Fusion 5 · UniSportX</h1>
<p align="center"><strong>Player Passports · Offline scoring · Verified results</strong></p>
<p align="center"><img width="680" src="https://raw.githubusercontent.com/UniSportX/.github/main/profile/assets/profile-badges.svg" alt="University Moratuwa · Challenge SpiritX 2.0 · Sport Volleyball"></p>
<p align="center"><a href="https://unisportx-web.vercel.app/"><b>Team website</b></a> &nbsp; · &nbsp; <a href="https://unisportx-web.vercel.app/#demo"><b>Try the match demo</b></a> &nbsp; · &nbsp; <a href="https://unisportx-web.vercel.app/#team"><b>Meet the team</b></a></p>

> **In development** · The team website and interactive example are live. The university platform is in development and its repositories are private.

## 🏐 About UniSportX

The Falcons lead 14–12 in the deciding set. The venue loses Wi‑Fi just as the final serve goes up. Can the scorer save the point? When should the fans see it? When should the standings change?

Those are three different moments. We're designing UniSportX so the scorer can save the rally immediately, fans can see the provisional result after sync, and the standings change only after verification.

<a href="https://unisportx-web.vercel.app/#demo"><img src="https://raw.githubusercontent.com/UniSportX/.github/main/profile/assets/score.svg" width="100%" alt="Try the sample match. Falcons lead Titans 14–12 in set five."></a>

<p align="center"><a href="https://unisportx-web.vercel.app/#demo">Play the last rally and sign off as both captains →</a></p>

## ⭐ Core features

| Area | What people will see | What the platform will do |
|---|---|---|
| 🪪 Player Passport | Athletes choose what to share. Officials check a QR code at the venue. | Separate public profiles from university eligibility records. |
| 🗓️ Tournaments | Coaches enter squads. Organizers publish fixtures. | Check eligibility and flag team or venue conflicts. |
| 📲 Courtside scoring | A tablet shows the score and which points still need to sync. | Preserve rally order and ignore duplicate submissions. |
| 🤝 Result verification | Captains confirm a score sheet or raise a dispute. | Record approvals against the same revision and keep a history of corrections. |
| 📊 Fan portal | Fans follow the match, standings and ratings. | Label live scores as provisional and use verified results for rankings. |

## 👥 Who uses it?

| Role | Match-day task |
|---|---|
| Athlete | Review the Player Passport and show eligibility at check-in. |
| Coach or university staff | Prepare the squad and resolve missing evidence. |
| Organizer or official | Schedule matches and decide disputed results. |
| Stat-keeper | Log rallies and reconcile any points recorded offline. |
| Captain | Review the final score on behalf of one team. |
| Fan | Follow the public score without access to private records. |

## 🧩 How the platform fits together

```mermaid
flowchart TD
  A[University workspace] --> W[React and Vite]
  B[Court tablet] --> W
  W -->|REST| N[NestJS API]
  N --> D[(PostgreSQL)]
  D --> Q[Outbox and BullMQ]
  Q --> R[Verified standings]
  N -->|Socket.io| P[Public scoreboard]
  R --> P
  classDef web fill:#10294d,color:#fff,stroke:#42bfff
  classDef result fill:#063b40,color:#fff,stroke:#29f1cc
  class A,B,W web
  class P,R result
```

## 🛠️ Engineering

| Area | Planned technology | Responsibility |
|---|---|---|
| Frontend | React, Vite, TypeScript, Tailwind CSS | Public portal, university workspace and offline tablet app |
| Match API | NestJS, Prisma, PostgreSQL | Memberships, competitions and score history |
| Live scores and jobs | Socket.io, Redis, BullMQ | Publish score updates and rebuild rankings |
| [Team website](https://unisportx-web.vercel.app/) | HTML, CSS, JavaScript, Vercel | Interactive demonstration with fictional teams |

## 👋 Team Fusion 5

<table>
<tr>
<td width="25%" align="center"><a href="https://github.com/Manuri2003"><img width="86" height="86" src="https://avatars.githubusercontent.com/u/191784838?s=180" alt=""><br><strong>Manuri Pabara</strong></a><br><sub>Player Passports &amp; access</sub></td>
<td width="25%" align="center"><a href="https://github.com/Nezz77"><img width="86" height="86" src="https://avatars.githubusercontent.com/u/88889196?s=180" alt=""><br><strong>Nesandu Hesitha</strong></a><br><sub>Tournaments &amp; results</sub></td>
<td width="25%" align="center"><a href="https://github.com/Ravindu200324511398"><img width="86" height="86" src="https://avatars.githubusercontent.com/u/201265961?s=180" alt=""><br><strong>Ravindu Saranga</strong></a><br><sub>Scoring &amp; offline sync</sub></td>
<td width="25%" align="center"><a href="https://github.com/senan-senujaya"><img width="86" height="86" src="https://avatars.githubusercontent.com/u/203865480?s=180" alt=""><br><strong>Senan Senujaya</strong></a><br><sub>Fan experience &amp; rankings</sub></td>
</tr>
</table>

Each of us works across the screens, API and tests for our part of the match. We review changes together where those parts meet.

## 🎓 Project background

| | |
|---|---|
| Institution | Faculty of Information Technology, University of Moratuwa, Sri Lanka |
| Project | SpiritX 2.0 · First round · 2026 |
| First release | University volleyball, from squad entry to verified standings |
| Later plans | Training records, badminton, tennis and certificates |

## 🔗 Explore

Visit the [platform overview](https://unisportx-web.vercel.app/#platform), [engineering notes](https://unisportx-web.vercel.app/#engineering) or [UniSportX brand assets](https://github.com/UniSportX/.github). The match demo runs in your browser with sample scores.

<p align="center"><a href="https://unisportx-web.vercel.app/"><img src="https://raw.githubusercontent.com/UniSportX/.github/main/profile/assets/footer.svg" width="100%" alt="UniSportX · Team Fusion 5"></a></p>
