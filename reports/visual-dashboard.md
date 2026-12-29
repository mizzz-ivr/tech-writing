# Writing Analytics — Decision Dashboard

> Analytics as of: 2026-12-29 · Freshness as of: 2026-12-29 · Derived from Repository metadata / publication registry / stored metric snapshots

## まず見る

| 判断軸 | 現在 |
| --- | --- |
| Published | **8** |
| Pipeline | Draft **1** / Review **0** |
| Last published | **2026-09-15** |
| Source freshness | Initial verification **5** / Verified **3** |
| Metric snapshots | **122** / observed span **124d** |
| Data Quality | **3件 — 下のData Qualityを確認** |
| Pipeline-only coverage gaps | **3** |
| GitHub → Writing Funnel | Themes **100** / Events **274** |
| 次の記事候補 | [技術記事を書いていたら、「コードの外側」の方が気になってきた](../articles/draft/260827-engineer-thinking-place/article.md) (`draft`) |

### 今の判断

- GitHub実装の未記事化evidence **274件** を、明示scopeで **100 themes** に整理しています。先頭theme: `ivRooom/Herta` / v1.1.0（1 events、代表: v1.1.0）。
- Published記事 **5件** はinitial verification未記録です。過去の確認日は推測せず、次回実確認時に `verified_at` を記録します。
- 7日Trendを実データだけで分析できる状態です。
- Data Quality findingが **3件** あります。記事追加より先に、必要ならmetadata整備対象として確認できます。
- 次記事候補の主な根拠: `communication`, `domains:developer-productivity (123d since last post)`, `technologies:GitHub (127d since last post)`

## Editorial Pipeline

![Editorial pipeline](./assets/pipeline.svg)

## Coverage Gaps

draft / reviewにはあるが、公開済みPortfolioではまだ示せていないclassificationです。

- **topics:** `engineering`, `writing`
- **portfolio_signals:** `communication`

## GitHub → Writing Funnel

> GitHub snapshot as of: **2026-12-29**

最近のpublic Repository実装を、明示的なConventional Commit scopeだけでtheme groupingして表示します。scopeが無いeventは無理にまとめません。tracked evidenceを含む監査用全件はContent Opportunities / Data Martで確認します。意味的な重複や重要度は推測しません。

| Repository | Theme | Events | Representative evidence | Latest |
| --- | --- | ---: | --- | --- |
| `ivRooom/Herta` | release | **1** | [v1.1.0](https://github.com/ivRooom/Herta/releases/tag/v1.1.0) | 2026-11-27 |
| `ivRooom/Herta` | release | **1** | [v1.0.0](https://github.com/ivRooom/Herta/releases/tag/v1.0.0) | 2026-11-22 |
| `ivRooom/Herta` | scope `bot` | **69** | [feat(bot): /game score のカードを計算基準に統一する (#1309)](https://github.com/ivRooom/Herta/pull/1310) | 2026-12-27 |
| `ivRooom/Herta` | scope `studio` | **21** | [feat(studio): コミュニティ統計 read API に契約 v9（overview activity の onlineRanking）を追加する (#1107)](https://github.com/ivRooom/Herta/pull/1109) | 2026-11-30 |
| `ivRooom/Herta` | scope `valorant` | **12** | [feat(valorant): S10-5 H1 night market start announcement post and button (#1315)](https://github.com/ivRooom/Herta/pull/1320) | 2026-12-29 |
| `ivRooom/Herta` | scope `x-embed` | **11** | [feat(x-embed): X動画の再生リンクを o.fixupx 形式へ切り替え、ボタン配置を整理する (#1279, #1280)](https://github.com/ivRooom/Herta/pull/1281) | 2026-12-26 |
| `ivRooom/Herta` | scope `game-accounts` | **9** | [test(game-accounts): S9-QA 5面一貫性テスト（Discord Embed 面） (ivrm-web #3392) [v2]](https://github.com/ivRooom/Herta/pull/1312) | 2026-12-28 |
| `ivRooom/Herta` | scope `worker` | **9** | [feat(worker): アチーブメント通知の下限 none で全ランクを Web 行きにする (#1110)](https://github.com/ivRooom/Herta/pull/1112) | 2026-12-01 |
| `ivRooom/Herta` | scope `senryu-detection` | **8** | [feat(senryu-detection): S7a2 Bot の季語・除外語 DB 読み替え (#1286)](https://github.com/ivRooom/Herta/pull/1317) | 2026-12-28 |
| `ivRooom/Herta` | scope `daily-bonus` | **8** | [fix(daily-bonus): 受取失敗 (unavailable) の理由を保持してログ・台帳に残す (#1056)](https://github.com/ivRooom/Herta/pull/1057) | 2026-11-27 |
| `ivRooom/Herta` | scope `api` | **5** | [feat(api): moderation Admin 連携と Safe Browsing の env 配線を追加する (Epic #1238)](https://github.com/ivRooom/Herta/pull/1268) | 2026-12-25 |
| `ivRooom/Herta` | scope `community` | **5** | [feat(community): 契約v12 (曜日別VC・曜日×時間帯・時間帯VC) とVC時間帯の収集を追加する (#1144)](https://github.com/ivRooom/Herta/pull/1145) | 2026-12-14 |

Raw untracked evidence **274件** → deterministic theme **100件**。Compression: **2.74x**。

Grouping: `release`は独立theme、`feat(scope)` / `fix(scope)`等は同一Repository内の明示scopeでgrouping、scope無しはsingleton。AI semantic clustering / significance scoreは使いません。

## Source Freshness

> Freshness as of: **2026-12-29**

技術的事実を最後に再確認した記録です。未記録の記事へ過去日付を推測して補完しません。現段階では任意のstale thresholdも置かず、initial verificationと経過日数をそのまま表示します。

| Article | Status | Verified at | Age | Commit refs |
| --- | --- | --- | ---: | ---: |
| [AI開発エージェントを「Repository is the Source of Truth」で動かしたら個人開発がかなり変わった話](../articles/published/repository-is-source-of-truth/article.md) | Needs initial verification | - | - | 0 |
| [GitHubプロフィールREADMEに「今日の開発活動」を自動表示してみた](../articles/published/github-profile-daily-activity/article.md) | Needs initial verification | - | - | 0 |
| [GitHubプロフィールをライブな開発ダッシュボードにしてみた](../articles/published/github-profile-live-dashboard/article.md) | Needs initial verification | - | - | 0 |
| [完成したと思ったコードが、PRを開いたら完成じゃなくなった](../articles/personal-dev-pr-ci.md) | Needs initial verification | - | - | 0 |
| [生成AIをAPI呼び出しで終わらせない — Secret・Quota・Kill Switchを分けるAI Runtime設計](../articles/ai-runtime-safety-boundary.md) | Needs initial verification | - | - | 0 |
| [自作GitHubプロフィールWidgetをStandalone OSSとして配布してみた](../articles/published/profile-signal-github-action/article.md) | Verified | 2026-08-28 | 123d | 0 |
| [GitHub Actionsの無料枠が尽きたので、AWSにセルフホストのGraviton runnerを立てた](../articles/published/260831-selfhosted-graviton-runner/article.md) | Verified | 2026-09-04 | 116d | 2 |
| [CI runnerを0台にしたかっただけなのに、2GBの壁とTerraformの「正解」にぶつかった](../articles/published/260831-runner-scale-to-zero-design/article.md) | Verified | 2026-09-15 | 105d | 3 |

## Portfolio Coverage

全classificationの詳細表は [Content Opportunities](./content-opportunities.md) に委譲し、ここでは分布だけを確認します。

### Domains

![Published domains](./assets/domains.svg)

### Technologies

![Technology coverage](./assets/technologies.svg)

### Portfolio Signals

![Portfolio signals](./assets/portfolio-signals.svg)

## Reactions

![Observed reactions](./assets/reactions.svg)

reaction chartはlikes / stocks / bookmarks / commentsのみを描画します。page viewsはData Martの観測値として保持します。`0` / `unavailable` / field missingは別状態で、単一のPopularity Scoreには集約しません。

| Article | Platform | Reactions / observed metrics |
| --- | --- | --- |
| [生成AIをAPI呼び出しで終わらせない — Secret・Quota・Kill Switchを分けるAI Runtime設計](https://zenn.dev/mizzz-ivr/articles/ai-runtime-safety-boundary) | zenn | metrics error |
| [完成したと思ったコードが、PRを開いたら完成じゃなくなった](https://zenn.dev/mizzz/articles/personal-dev-pr-ci) | zenn | likes 1 · bookmarks 0 · comments 0 · page_views unavailable |
| [CI runnerを0台にしたかっただけなのに、2GBの壁とTerraformの「正解」にぶつかった](https://qiita.com/mizzz-ivr/items/a9f22a303c22b774963c) | qiita | likes 0 · stocks 0 · comments 0 · page_views 408 |
| [GitHub Actionsの無料枠が尽きたので、AWSにセルフホストのGraviton runnerを立てた](https://qiita.com/mizzz-ivr/items/e4c663c7f5d3f82fd0a9) | qiita | likes 0 · stocks 0 · comments 0 · page_views 445 |
| [GitHubプロフィールREADMEに「今日の開発活動」を自動表示してみた](https://qiita.com/mizzz-ivr/items/73bd3a3874aa8adacc1a) | qiita | likes 0 · stocks 2 · comments 0 · page_views 397 |
| [GitHubプロフィールをライブな開発ダッシュボードにしてみた](https://qiita.com/mizzz-ivr/items/b5cc51f17c9d9e69f630) | qiita | likes 0 · stocks 0 · comments 0 · page_views 348 |
| [自作GitHubプロフィールWidgetをStandalone OSSとして配布してみた](https://qiita.com/mizzz-ivr/items/f20a2d58f623097a5904) | qiita | likes 1 · stocks 1 · comments 0 · page_views 488 |
| [AI開発エージェントを「Repository is the Source of Truth」で動かしたら個人開発がかなり変わった話](https://qiita.com/mizzz-ivr/items/44cd3077d732eea1bf6e) | qiita | likes 0 · stocks 0 · comments 0 · page_views 578 |

## Trend Readiness

- Snapshot count: **122**
- First snapshot: **2026-08-27**
- Latest snapshot: **2026-12-29**
- Observed span: **124 days**

| Window | Status |
| --- | --- |
| 7d | **Ready** |
| 30d | **Ready** |
| 90d | **Ready** |

履歴不足時は推測・直線補間・synthetic historyを作りません。

## Data Quality

- `personal-dev-pr-ci`: `domains` が未分類
- `personal-dev-pr-ci`: `languages` が未分類
- `personal-dev-pr-ci`: `technologies` が未分類

## Analysis Data

- [Normalized Writing Analytics Data Mart](../data/analytics/writing-analytics.json) — 集計・分析用の共通derived JSON
- [Public Writing Portfolio JSON](../data/exports/writing-portfolio.json) — 外部公開向けstable schema
- [Writing Profile](./writing-profile.md) — 詳細テキスト分析
- [Content Opportunities](./content-opportunities.md) — coverage全件・次記事推薦の詳細

## Source of Truth

- Article metadata: `articles/**`
- Platform-native analytics evidence: `metadata/platform-native-analytics.yml`
- Publication registry: `ideas/published.md`
- Raw external metrics: `data/metrics/YYYY-MM-DD.json`
- Raw GitHub writing evidence: `data/github-funnel/YYYY-MM-DD.json`
- Data Mart / Dashboard / reports: **derived / regeneratable**
