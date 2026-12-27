<div align="center">

<p>
  <img src="assets/brand/cfpilot-lockup.svg" alt="CFPilot" width="360">
</p>

# CFPilot · Fork UI Multiplateforme

**Fork visuel de [xmwengxing/CFPilot](https://github.com/xmwengxing/CFPilot) doté des thèmes Nocturnal Marine (sombre) &amp; Soft Mist (clair) sur tous les clients**

<sub>Micro-noyau proxy Cloudflare · Optimiseur IP à connexion réelle · Relais aveugle &amp; moniteur cloud · Réseau +mesh · Synchronisé sur `v0.82.0`</sub>

<p>
  <a href="./README.md">简体中文</a>
  &nbsp;·&nbsp;
  <a href="./README.en.md">English</a>
  &nbsp;·&nbsp;
  <a href="./README.ja.md">日本語</a>
  &nbsp;·&nbsp;
  <strong>Français</strong>
</p>

<p>
  <img src="https://img.shields.io/badge/Upstream-v0.82.0-1267b5?style=flat-square" alt="Upstream v0.82.0">
  <img src="https://img.shields.io/badge/Themes-Nocturnal%20Marine%20%7C%20Soft%20Mist-1f6feb?style=flat-square" alt="Dual Themes">
  <img src="https://img.shields.io/badge/Targets-Desktop%20%7C%20Android%20%7C%20%2Bmesh%20%7C%20Cloud-2782d5?style=flat-square" alt="Cross-Platform">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0--only-2EA44F?style=flat-square" alt="AGPL-3.0-only"></a>
</p>

</div>

---

> [!NOTE]
> **Déclaration de fork UI & attribution**
>
> Ce dépôt est un **fork de refonte UI multiplateforme** du projet open source **[xmwengxing/CFPilot](https://github.com/xmwengxing/CFPilot)** de [@xmwengxing](https://github.com/xmwengxing) (aligné sur l'amont `v0.82.0`, sous licence `AGPL-3.0-only`).
>
> - **Noyau amont intégralement préservé** : moteur proxy, déploiement séparé, scan IP local, relais aveugle, moniteur cloud et réseau `+mesh` proviennent directement du projet amont.
> - **Double thème unifié (*Nocturnal Marine* sombre & *Soft Mist* clair)** sur **Desktop (Windows / macOS / Linux)**, **Android**, **Android `+mesh`** (DayNight natif) et le **panneau Web Cloudflare**.
> - Pour la version officielle ou les tickets liés au noyau, consultez [xmwengxing/CFPilot](https://github.com/xmwengxing/CFPilot).

<details>
<summary><strong>Aperçus multiplateformes (Windows / macOS / Android / Android +mesh / Panneau Cloud · Sombre &amp; Clair)</strong></summary>

#### Client Desktop Windows
| Sombre (*Nocturnal Marine*) | Clair (*Soft Mist*) |
| :---: | :---: |
| ![Windows Dark](docs/images/ui-preview-dark.png) | ![Windows Light](docs/images/ui-preview-light.png) |

#### Client Desktop macOS (WKWebView)
| Sombre | Clair |
| :---: | :---: |
| ![macOS Dark](docs/images/macos-preview-dark.png) | ![macOS Light](docs/images/macos-preview-light.png) |

#### Client Principal Android
| Sombre | Clair |
| :---: | :---: |
| ![Android Dark](docs/images/android-preview-dark.png) | ![Android Light](docs/images/android-preview-light.png) |

#### Client Autonome Android +mesh
| Sombre | Clair |
| :---: | :---: |
| ![Android Mesh Dark](docs/images/android-mesh-preview-dark.png) | ![Android Mesh Light](docs/images/android-mesh-preview-light.png) |

#### Console Web Cloudflare
| Sombre | Clair |
| :---: | :---: |
| ![Cloud Panel Dark](docs/images/panel-preview-dark.png) | ![Cloud Panel Light](docs/images/panel-preview-light.png) |

</details>

---

## Capacités & Déploiement rapide

- **Architecture séparée contrôle / données** (Pages + Pages/Workers) avec scan IP local à connexion réelle (`cfpilot scan` / `cfpilot test`) et abonnements auto-détectés (Clash/mihomo, sing-box, Base64).
- **Relais aveugle, moniteur cloud & `+mesh`** : relais zéro-connaissance (`Noise IKpsk2 + ChaCha20-Poly1305`), tableau de bord D1 et liens d'invitation en un clic.

```bash
npx -y cfpilot@latest deploy   # Déploiement interactif (Node.js 18+)
npm i -g cfpilot
cfpilot scan                   # Optimisation IP locale
```

Les guides complets (Docker, permissions API Token, variables d'environnement, clés KV, compatibilité client et FAQ) figurent dans le manuel principal ([README.md](./README.md)).

---

## Avertissement & Licence

> [!WARNING]
> Projet destiné uniquement à l'apprentissage et à la recherche réseau. Respectez les lois locales et les conditions d'utilisation de Cloudflare.

Distribué sous licence **[AGPL-3.0-only](./LICENSE)**.
