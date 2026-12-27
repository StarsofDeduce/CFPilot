<div align="center">

<p>
  <img src="assets/brand/cfpilot-lockup.svg" alt="CFPilot" width="360">
</p>

# CFPilot · 全端末 UI 刷新フォーク

**[xmwengxing/CFPilot](https://github.com/xmwengxing/CFPilot) に Nocturnal Marine（暗色）＆ Soft Mist（明色）デュアルテーマを統合した全端末 UI 美化フォーク**

<sub>Cloudflare プロキシマイクロカーネル · ローカル実接続 IP 最適化 · ブラインドリレー＆クラウド監視 · 拠点間メッシュ（+mesh） · 上流 `v0.82.0` 同期</sub>

<p>
  <a href="./README.md">简体中文</a>
  &nbsp;·&nbsp;
  <a href="./README.en.md">English</a>
  &nbsp;·&nbsp;
  <strong>日本語</strong>
  &nbsp;·&nbsp;
  <a href="./README.fr.md">Français</a>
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
> **UI 刷新フォーク宣言＆原著者への謝辞**
>
> 本リポジトリは [@xmwengxing](https://github.com/xmwengxing) 氏によるオープンソースプロジェクト **[xmwengxing/CFPilot](https://github.com/xmwengxing/CFPilot)** の**全端末 UI 美化フォーク**です（上流 `v0.82.0` 同期済み、`AGPL-3.0-only` 継承）。
>
> - **コア機能は完全維持**：プロキシカーネル、分離デプロイ、ローカル実接続スキャン、ブラインドリレー／クラウド監視台、`+mesh` 拠点間接続はすべて上流そのまま維持しています。
> - **全端末統一デュアルテーマ（Nocturnal Marine 暗色 / Soft Mist 明色）**：
>   - **デスクトップ（Windows / macOS / Linux）**：左ナビゲーションレール・スモークガラスカード・フロストカプセルボタンおよび macOS システム外観連動背景色。
>   - **Android メインアプリ**：ネイティブ DayNight スプラッシュ・ステータスバー連動・縦画面タッチ最適化。
>   - **Android `+mesh` 独立クライアント**：ネイティブカード構成と `values` / `values-night` 完全対応。
>   - **Cloudflare Web 管理コンソール**：PC／モバイル両対応の深海スモーク暗色＆淡霧明色 UI。
> - 公式版およびコア機能の不具合報告は原リポジトリ [xmwengxing/CFPilot](https://github.com/xmwengxing/CFPilot) へお願いします。

<details>
<summary><strong>全端末 UI プレビューを展開（Windows / macOS / Android / Android +mesh / クラウド Web · 暗色＆明色）</strong></summary>

#### Windows デスクトップ版
| 暗色（Nocturnal Marine） | 明色（Soft Mist） |
| :---: | :---: |
| ![Windows Dark](docs/images/ui-preview-dark.png) | ![Windows Light](docs/images/ui-preview-light.png) |

#### macOS デスクトップ版（WKWebView）
| 暗色 | 明色 |
| :---: | :---: |
| ![macOS Dark](docs/images/macos-preview-dark.png) | ![macOS Light](docs/images/macos-preview-light.png) |

#### Android メインアプリ
| 暗色 | 明色 |
| :---: | :---: |
| ![Android Dark](docs/images/android-preview-dark.png) | ![Android Light](docs/images/android-preview-light.png) |

#### Android +mesh 独立クライアント
| 暗色 | 明色 |
| :---: | :---: |
| ![Android Mesh Dark](docs/images/android-mesh-preview-dark.png) | ![Android Mesh Light](docs/images/android-mesh-preview-light.png) |

#### Cloudflare クラウド Web 管理画面
| 暗色 | 明色 |
| :---: | :---: |
| ![Cloud Panel Dark](docs/images/panel-preview-dark.png) | ![Cloud Panel Light](docs/images/panel-preview-light.png) |

</details>

---

## 主な特徴

- **コントロール面＋データ面分離デプロイ**：管理パネルは Pages、データ転送面は Pages（既定）または Workers で運用し、ローカル実接続スキャン（`cfpilot scan` / `cfpilot test`）により導通不能な IP を除外。
- **ブラインドリレー・クラウド監視・`+mesh`**：`Noise IKpsk2 + ChaCha20-Poly1305` エンドツーエンド暗号化によるゼロ知識リレー（Workers + Durable Objects）、D1 監視パネル、招待リンクによるワンクリック VPN メッシュ参加。

## クイックデプロイ

```bash
npx -y cfpilot@latest deploy   # 対話式デプロイ（Node.js 18+）
npm i -g cfpilot               # グローバル CLI 導入
cfpilot scan                   # ローカル実接続 IP 最適化
```

詳細な Docker 手順、API Token 権限、環境変数・KV キー一覧およびクライアント互換性は主ドキュメント（[README.md](./README.md)）を参照してください。

---

## 免責事項とライセンス

> [!WARNING]
> 本プロジェクトは学習およびネットワーク技術研究のみを目的としています。現地の法令および Cloudflare 利用規約を遵守してください。

**[AGPL-3.0-only](./LICENSE)** に基づき公開されています（改変版をネットワークサービスとして提供する場合も改変ソースコードの公開が必要です）。
