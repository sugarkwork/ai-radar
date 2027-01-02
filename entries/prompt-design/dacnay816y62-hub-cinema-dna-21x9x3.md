---
name: "CINEMA DNA"
genre: "prompt-design"
url: "https://github.com/dacnay816y62-hub/cinema-dna-21x9x3"
repo: "dacnay816y62-hub/cinema-dna-21x9x3"
license: "unknown"
stars: 1861
language: "HTML"
created: "2026-07-20"
updated: "2026-12-02"
forks: 170
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 11
size_kb: 94897
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはREADMEに明記されておらず、取得済みメタデータでも不明。素材やコードの利用条件は確認できていない。生成品質や記載された効果は独立検証されていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2130076136139092359"]
fetched_at: "2027-01-02T06:30:20.529760+00:00"
---

# CINEMA DNA

## 出来ること

- READMEによると、ストーリー・人物・シーン・参考画像から、映画風の静止画設計、1・3・9枚の分鏡、動画生成向けプロンプトを作成するAgent Skill。構図、カメラ位置、光、色、フィルム質感、鏡頭間の連続性を扱い、画像生成は利用環境にあるバックエンドに応じて任意で行う。コピーとTXTダウンロードができるHTMLワークベンチも案内されている。

## 目的・背景

- 映画的な画面を、人物の動作や空間、観客に伝える情報、鏡頭間の変化を考慮した具体的な鏡頭設計に整理し、画像生成や動画生成の前期作業に使うことを目的としている。READMEは、Skillが創作判断・プロンプト・生成編成を担い、実際の画像・動画生成は利用環境のモデルが担うと説明している。

## 依存関係

- READMEには、画像や動画の生成には利用環境が提供するモデルまたはバックエンドが必要で、Skill自体にモデル、APIキー、動画生成サービスは含まれないとある。HTMLワークベンチはCDNに依存せずオフラインで開けると記載。生成器の利用にはPython標準ライブラリを使うと説明されている。

## 実行条件

- README記載のインストール例は `npx skills add dacnay816y62-hub/cinema-dna-21x9x3 --skill cinema-dna-21x9x3`。ワークベンチはZIPを解凍して `分镜预演台/分镜预演台.html`（README上のファイル名）を開く方法が案内されている。画像・動画生成の利用条件は、使用する環境とバックエンドに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのCLI例などでSkillをインストールする。2. `cinema-dna-21x9x3` を指定し、ストーリーや参考画像、希望する鏡頭数・画風・制約を伝える。3. 必要なら画像生成を依頼し、鏡頭設計と連続性を確認する。4. 動画用プロンプトやHTMLワークベンチを出力し、ワークベンチではプロンプトをコピーするかTXTで保存する。

## 変更履歴

- 2027-01-02: 初回登録
