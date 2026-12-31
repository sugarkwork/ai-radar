---
name: "AIカルテ（ai-karute）v2"
genre: "prompt-other"
url: "https://github.com/yebisu0529-ship-it/ai-karute"
repo: "yebisu0529-ship-it/ai-karute"
license: "MIT"
stars: 6
language: "Python"
created: "2026-12-30"
updated: "2026-12-31"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 4187
archived: false
flags: ["unverified"]
risk_notes: "READMEで説明される機能・手順・出力形式を記載。生成物の品質や分析の妥当性は独立検証していない。対AI MBTI等はREADME自身が独自分類・参考情報と説明し、標準化検査や専門診断ではないとしている。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/studio_yebisu/status/2138608855630111126"]
fetched_at: "2026-12-31T17:46:12.001820+00:00"
---

# AIカルテ（ai-karute）v2

## 出来ること

- 自分がAIに送った依頼・訂正・最終判断から、仕事が進む条件やつまずきやすい条件を振り返る本人用レポートと、匿名化した要点を共有するX公開用キットを作る。READMEによると、本人用は全7章のHTML・A4 PDF、公開用はHTML、19秒MP4、PNGカード5枚、一覧画像、投稿案を含む。Web版ChatGPT・Claude・Geminiに貼り付けるPROMPT.mdも用意されている。対AI MBTIやIQ・EQ等の見立ては、README上では独自分類または会話で観察できた行動に基づく参考情報で、標準化検査・専門診断ではない。

## 目的・背景

- AIとのやり取りを材料に、判断の背景、強みが裏目に出る条件、つまずき、改善策や次の30日間の試行案を本人用に整理し、共有用の内容を分けて作る。READMEの例では、調査を続けて公開が遅れる傾向に対し、問いを一つ書いて時間を区切る行動案を示す。

## 依存関係

- README記載のローカル出力環境：HTMLと投稿案はPython 3。A4 PDFはChrome、EdgeまたはChromium。PNG・MP4はPillowと日本語フォントが必要で、動画生成にはlibx264対応FFmpegが必要。PDF用ブラウザーとフォントは環境変数でも指定できる。Web版AIへのPROMPT.md貼り付けは、利用するAIサービスとその実行環境に依存する。

## 実行条件

- エージェント利用では、スキルを読み込めてPython 3を実行できる環境が必要。README記載の導入例は `npx skills add yebisu0529-ship-it/ai-karute --skill ai-karute`、Claude Codeでは `/plugin marketplace add yebisu0529-ship-it/ai-karute`。Web版ではPROMPT.mdの枠をコピーしてChatGPT、ClaudeまたはGeminiに貼る。履歴が見えない場合は本人の発言抜粋を渡す。PDFや動画を直接作れるかはチャットの実行環境次第。本人用レポートを含む親フォルダーを共有しないこと、公開前にpublic内の内容を確認することをREADMEが案内している。自動投稿はしない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Web版ならPROMPT.mdの枠をコピーして、利用中のAIに貼る。エージェント版ならREADME記載のコマンドでスキルを導入し、`/ai-karute` または「ai-karute を使ってAIカルテを作って」と依頼する。2. 必要に応じて、個人名や機密を除いた自分の依頼・訂正・最終判断の発言を渡す。3. 生成後、本人用とpublicフォルダーを分けて保管し、公開前に匿名化や個人・仕事を特定できる情報が残っていないか確認する。PDF・MP4等の直接生成にはREADME記載の依存環境が必要。

## 変更履歴

- 2026-12-31: 初回登録
