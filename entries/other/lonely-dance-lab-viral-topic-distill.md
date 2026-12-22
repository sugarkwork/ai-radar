---
name: "Viral Topic Distill"
genre: "other"
url: "https://github.com/lonely-dance-lab/viral-topic-distill"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。料金・無料枠・Keyの非保存はREADMEの記載に基づく。元投稿にあるX・小紅書・抖音の扱いは有料対標として任意。抖音の取得結果には再生数が含まれない。"
repo: "lonely-dance-lab/viral-topic-distill"
stars: 536
forks: 79
open_issues: 0
size_kb: 654
language: "HTML"
created: "2026-12-10"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 17
commits_90d: 17
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/lwssfxhj/status/2134893630045446362"]
fetched_at: "2026-12-21T08:15:37.986770+00:00"
---

# Viral Topic Distill

## 出来ること

- YouTube・TikTok・Redditの投稿、対標チャネル、コメントを収集し、作者の説明では根拠付きの企画案を10件生成する。Web版とAgent skill版があり、X・小紅書・抖音は有料の追加調査に対応する。

## 目的・背景

- 競合の投稿やコメントから企画の材料を集める。Agent版では動画尺別の分類、再生数中央値の計算、冒頭字幕の確認、コメントの質問・不満・推薦依頼などへの分類を行うと作者は説明している。

## 依存関係

- 両版ともMonidのデータAPIとKeyを使用する。Agent版はMonid CLIも必要。ローカルWeb版はPython 3のみで追加依存なしとREADMEに記載。

## 実行条件

- Web版はMonidのKeyを使用する。README記載の無料API枠は3平台合計で毎時50回、毎日200回。企画生成のGemini呼び出しは有料とされる。Web公開版ではKeyが転送サービスを経由すると作者が説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. MonidでKeyを作成する。\n2. https://topic.aigce.com を開き、Keyを入力して残高を確認する。\n3. キーワード、対標チャネル、Redditコミュニティ、自分の定位を入力する。有料対標は任意。\n4. 呼び出し回数と最大費用の表示を確認し、「开始搜集」を押す。\n5. 結果取得後「出选题」を押し、Markdownをコピーするかデータをダウンロードする。

## 変更履歴

- 2026-12-22: 初回登録
