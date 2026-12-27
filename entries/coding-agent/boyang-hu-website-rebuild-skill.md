---
name: "website-rebuild-skill"
genre: "coding-agent"
url: "https://github.com/boyang-hu/website-rebuild-skill"
repo: "boyang-hu/website-rebuild-skill"
license: "MIT"
stars: 2025
language: "JavaScript"
created: "2026-08-11"
updated: "2026-11-22"
forks: 349
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 13
size_kb: 2169
archived: false
flags: ["unverified"]
risk_notes: "ピクセル一致や対応サイトの実績はREADMEにある作者の報告で、独立実測ではない。実用時の再現性は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/bkdgiffug/status/2136947160620933473"]
fetched_at: "2026-12-27T04:27:35.279496+00:00"
---

# website-rebuild-skill

## 出来ること

- Agent Skills対応エージェント向けのウェブサイト調査・再構築用スキル。READMEでは、サイトの読み取り専用スナップショット作成、圧縮コードの解析と行番号による出典追跡、ページや挙動の再構築、コンソール・ネットワーク・DOM・幾何・ピクセルの比較、工程記録を含むと説明している。Claude CodeやCodexを含む複数ランタイムでの利用を想定。実績や精度に関する数値は作者の報告。

## 目的・背景

- 見た目を似せるだけでなく、元サイトを証拠資料として調べ、再構築したページと挙動の差を記録しながら工程を進めることを目的としている。READMEは、生成物を既定で非公開・noindex・未デプロイとし、公開可否の判断を利用者に委ねると説明している。

## 依存関係

- READMEの前提としてNode.js 22以上、ローカルにインストールしたChromeまたはChromium、npx（個別工程で外部ツールを起動する場合）が挙げられている。READMEは源码化前のツールチェーンをnpmパッケージ不要と説明している。

## 実行条件

- READMEでは、静的構築物やクライアント側のWebGL・Canvas等を含む複数のサイト形態を対象例としている。サーバー側の挙動が主体でクライアント側に移植対象がないサイトや、Waybackに保存がない消失サイトは制約として記載。サイトごとの実行可能性は事前判定する設計と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22以上とChrome/Chromiumを用意する。2. `npx website-rebuild-skill`でインストールするか、リポジトリ内の`skills/website-rebuild/`をエージェントのskillsディレクトリへコピーする。3. エージェントに対象URLと再構築したい旨を伝える。4. 範囲、到達レベル、外部依存の扱い、公開可否などの判断に回答する。

## 変更履歴

- 2026-12-27: 初回登録
