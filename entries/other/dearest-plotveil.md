---
name: "PlotVeil"
genre: "other"
url: "https://github.com/Dearest/plotveil"
repo: "Dearest/plotveil"
license: "MIT"
stars: 1
language: "TypeScript"
created: "2026-09-21"
updated: "2026-10-11"
forks: 0
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 21709
archived: false
flags: ["unverified"]
risk_notes: "READMEの評価は英語・中国語・日本語を含む合成サンプル10件での回帰確認であり、本番の多言語精度や一般的な有効性を示すものではありません。Chrome Web Store掲載は審査中と記載されています。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138266638034018400"]
fetched_at: "2026-12-31T12:29:16.026843+00:00"
---

# PlotVeil

## 出来ること

- YouTubeコメントを、視聴中の動画タイトルや利用者が保護対象にしたタイトルと照合し、具体的な筋書きの出来事、登場人物の運命、結末、どんでん返し、試合結果を明かす内容か判定します。判定中はコメントを覆い、該当判定のときは覆いを維持します。通信エラー、クォータ拒否、形式不正の回答でも覆いを維持し、表示は利用者が明示的に操作します。

## 目的・背景

- キーワード単位ではなく、コメントを現在の動画内容に照らして判定し、具体的なネタバレを避けるためのChrome拡張です。READMEによると、JevのNoul判定をコメントごとに1回行い、自由文生成やチャットモデルは判定経路に含みません。

## 依存関係

- README記載の構成はWXT、React、TypeScript、Tailwind v4、Chrome Manifest V3です。判定はCloudflare Worker経由でTypeSafe AIのSystem One APIへ送信し、APIキーはWorker secretとして保持すると説明されています。

## 実行条件

- 開発環境はNode 24とpnpm。READMEには、Chrome Web Store掲載は審査中で、plotveil.appからzipを取得してunpacked extensionとして読み込む手順が案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従いplotveil.appから拡張zipを取得し、Chromeでunpacked extensionとして読み込みます。判定の閾値はeasygoing 0.85、standard 0.7、cautious 0.5から選択でき、READMEでは閾値を下げると覆われるコメントが増え、誤検出率も上がると説明されています。

## 変更履歴

- 2026-12-31: 初回登録
