<div align="center">

# `$ ssh mahfuz@dhaka`

**Mahfuzur Rahman** · Software Engineer @ xCloud<br/>
<sub>Backend-first full-stack engineer. I ship hosting features by day and build software factories that ship while I sleep.</sub>

<p>
  <a href="https://komarev.com/ghpvc/?username=mahfuz-rahman007&label=Profile%20views&color=0e75b6&style=flat-square"><img src="https://komarev.com/ghpvc/?username=mahfuz-rahman007&label=Profile%20views&color=0e75b6&style=flat-square" alt="Profile views" /></a>
  <img src="https://img.shields.io/badge/Dhaka%2C%20Bangladesh-1f6feb?style=flat-square" alt="Dhaka, Bangladesh" />
  <img src="https://img.shields.io/badge/uptime-since%20Nov%202025%20%40%20xCloud-0ea5e9?style=flat-square" alt="At xCloud since November 2025" />
  <img src="https://img.shields.io/badge/merged%20upstream-29%20PRs-2ea043?style=flat-square&logo=github&logoColor=white" alt="29 pull requests merged upstream" />
</p>

</div>

```console
mahfuz@dhaka:~$ systemctl status mahfuz.service
● mahfuz.service - Backend-first full-stack engineer
     Loaded: loaded (/bd/dhaka; enabled; preset: curious)
     Active: active (shipping) @ xCloud since Nov 2025
   Main PID: 007 (laravel)
      Tasks: 5 (see `docker ps` below)
     Memory: 8G laptop, so the agents live on a VPS
     CGroup: /php/laravel  /vue/nuxt  /react/next  /node  /docker

Dec 2026 mahfuz[007]: 29 pull requests merged upstream. No restarts required.
```

## `$ docker ps`

What is running right now:

| Container | Image | Status |
|---|---|---|
| `xcloud` | `laravel` · `vue` | 🟢 **Up since Nov 2025.** Product and code for the hosting platform, shipped with the team |
| `oneclick-factory` | `go` · `claude` | 🟢 **Up.** One-click app deployment: open-source apps packaged, reviewed and shipped by agent loops |
| `story-engine` | `three.js` · `local-tts` | 🟡 **Building.** A reusable 3D character kit and story-to-video pipeline, so no scene is ever rebuilt twice |
| `thesis` | `security` × `ai` | 🟡 **Running.** University thesis where server and network security meets AI |
| `floating-assistant` | `voice-first` | ⚪ **Created.** A hands-free assistant that follows me from laptop to phone. UI first, architecture second |

## `$ cat factory.md`

My favourite thing to work on: a software factory. An orchestrator on a Go runtime runs background worker loops, each one a small Claude-powered specialist, and together they turn "this open-source app looks useful" into a one-click deployable image.

```mermaid
flowchart TB
    subgraph build ["1 · build"]
        direction LR
        A([scout]) --> B([researcher]) --> C([writer]) --> D([reviewer])
    end
    subgraph ship ["2 · ship"]
        direction LR
        E([QA]) --> F([fixer]) --> G([merger]) --> H([messenger])
    end
    subgraph loops ["always-on loops"]
        direction LR
        I([update watcher]) ~~~ J([image health check])
    end
    build --> ship
```

The rule of the floor: automate everything that can be automated, and keep the token bill small while doing it.

## `$ git log --merged --author=mahfuz`

29 pull requests merged outside my own repos. Most are small, all are useful to someone.

| Where | What | Merged |
|---|---|:-:|
| [`laravel/framework`](https://github.com/laravel/framework) · [`docs`](https://github.com/laravel/docs) · [`ai`](https://github.com/laravel/ai) | Type-safety and documentation fixes in the Laravel ecosystem | **6** |
| [`xCloud-Oneclick`](https://github.com/xCloud-Oneclick) | Multi-arch images for the One-Click catalogue: emdash, Cal.com, Parseable, KeeWeb, SQL Chat, tinyfeed and more | **14** |
| 8 upstream open-source apps | Node base-image security bumps in their Docker images | **8** |
| [`louislam/uptime-kuma-wiki`](https://github.com/louislam/uptime-kuma-wiki/pull/190) | Hosting documentation | **1** |

<details>
  <summary><strong>Laravel</strong> — tiny patches, real ecosystem surface area</summary>

| Repo | Pull request | Impact |
|---|---|---|
| `laravel/framework` | [#59875](https://github.com/laravel/framework/pull/59875) | Fixed a PHPDoc typo in `MigrationRepositoryInterface` |
| `laravel/framework` | [#59876](https://github.com/laravel/framework/pull/59876) | Corrected the `getMigrationBatches` return type annotation |
| `laravel/docs` | [#11174](https://github.com/laravel/docs/pull/11174) | Documented `min_ratio`, `max_ratio`, and `ratioBetween` image dimension constraints |
| `laravel/ai` | [#516](https://github.com/laravel/ai/pull/516) | Added a missing type hint to the `$quality` parameter in `defaultImageOptions` |
| `laravel/ai` | [#517](https://github.com/laravel/ai/pull/517) | Added a missing parameter name in `EmbeddingsResponse` PHPDoc |
| `laravel/ai` | [#518](https://github.com/laravel/ai/pull/518) | Added a missing type declaration to the `ToolResult::$result` property |

</details>

<details>
  <summary><strong>Upstream Docker security patches</strong> — keeping other people's images safe to run</summary>

| Repo | Pull request |
|---|---|
| `SillyTavern/SillyTavern` | [#6167](https://github.com/SillyTavern/SillyTavern/pull/6167) |
| `steel-dev/steel-browser` | [#392](https://github.com/steel-dev/steel-browser/pull/392) |
| `PerformanC/NodeLink` | [#257](https://github.com/PerformanC/NodeLink/pull/257) |
| `xemle/home-gallery` | [#235](https://github.com/xemle/home-gallery/pull/235) |
| `foldergram/foldergram` | [#101](https://github.com/foldergram/foldergram/pull/101) |
| `GeneBO98/tradetally` | [#421](https://github.com/GeneBO98/tradetally/pull/421) |
| `Wingysam/Christmas-Community` | [#207](https://github.com/Wingysam/Christmas-Community/pull/207) |
| `DumbWareio/DumbWhoIs` | [#33](https://github.com/DumbWareio/DumbWhoIs/pull/33) |

</details>

> I like small, precise contributions: the kind that reduce ambiguity for the next developer reading the code or docs at 2 AM. Not glamorous, but very Laravel.

## `$ ls ~/toolbox`

**Daily drivers**

<p>
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vue-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue" />
  <img src="https://img.shields.io/badge/Nuxt-00DC82?style=flat-square&logo=nuxt&logoColor=white" alt="Nuxt" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
</p>

**Data and infrastructure**

<p>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

**Lately on the bench**

<p>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/MCP-111827?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js" />
</p>

## `$ tail -f notes.log`

I write short practical notes on Laravel internals, search, deployment and backend engineering on **[DEV Community](https://dev.to/devmahfuz)**, and talk through what I am building on **[YouTube](https://www.youtube.com/@pragmaticmahfuz)**.

## `$ ping mahfuz`

Replies fastest to:

- software engineering opportunities
- Laravel and full-stack product work
- backend-heavy projects with real scale or reliability concerns
- meaningful collaboration with smart builders

<p>
  <a href="https://mahfujrahman.com"><img src="https://img.shields.io/badge/Portfolio-0f172a?style=for-the-badge&logo=astro&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/mahfuzur-rahman-44723728a/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://dev.to/devmahfuz"><img src="https://img.shields.io/badge/DEV-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="DEV" /></a>
  <a href="mailto:mahfuz0rahman00@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<div align="center">
  <sub>Last deployed: December 2026 · zero downtime, as usual.</sub>
</div>
