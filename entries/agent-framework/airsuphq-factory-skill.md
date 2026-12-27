---
name: "Factory"
genre: "agent-framework"
url: "https://github.com/AirsupHQ/factory-skill"
repo: "AirsupHQ/factory-skill"
license: "unknown"
stars: 419
language: "JavaScript"
created: "2026-10-12"
updated: "2026-10-12"
forks: 65
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 7525
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131116491399377128"]
fetched_at: "2026-12-27T23:45:42.816019+00:00"
---

# Factory

## 出来ること

- READMEによると、入力した生産ラインの説明から工程（ステーション、サイクル時間、バッチ、故障率、歩留まり）を作り、需要に合わせて設備数を算定し、離散事象シミュレーションで検査したうえで、稼働する機械や製品の流れを表示する単一HTMLを生成します。画面には日次スループット、タクト、WIP、リードタイム、各ステーションの稼働・ブロック・材料待ち・停止、ボトルネックを表示し、設備数・サイクル時間・バッファを変更した予測も行うと説明されています。

## 目的・背景

- READMEは、自然文で工場を説明し、シミュレーションを実行できるミニチュア3D工場として出力するClaude Code向けエージェントスキルと説明しています。掲載されているギャラリー例は、このスキルでClaudeが作成したものだとREADMEが述べています。

## 依存関係

- READMEでは、スクリプトはNode組み込み機能のみを使い、npm installやAPIキーは不要としています。three.js r185と使用アドオンをバンドルしていると記載されています。Playwrightはcapture.mjsとrecord.mjsで任意です。

## 実行条件

- スクリプトの実行にはNode 20以上、生成ページの表示にはWebGL2対応ブラウザーが必要とREADMEにあります。Node環境がないホストでもSKILL.mdに従って仕様を書くことはできると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のインストール例は `npx skills add AirsupHQ/factory-skill -g -a claude-code`。Claude Codeで `/factory a line that makes 2,000 e-bike motors a day` のように依頼します。スクリプトを直接使う場合は `node scripts/check.mjs examples/ebike-motors/spec.js` でラインを算定・検査し、`node scripts/build.mjs examples/ebike-motors/spec.js` でHTMLを生成する例が載っています。

## 変更履歴

- 2026-12-27: 初回登録
