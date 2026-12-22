---
name: "万物入画 · Ink in Motion"
genre: "video-gen"
url: "https://github.com/andyhuo520/ink-in-motion"
flags: ["unverified"]
risk_notes: "READMEでは放映ページの動画は720pと説明されている。1080pは精品版の生成設定。料金は生成時の見積もりによる。ライセンス条件は確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "andyhuo520/ink-in-motion"
stars: 117
forks: 19
open_issues: 0
size_kb: 432327
language: "Python"
created: "2026-12-18"
updated: "2026-12-18"
archived: false
license: "unknown"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134873840870408383"]
fetched_at: "2026-12-21T07:22:20.908728+00:00"
---

# 万物入画 · Ink in Motion

## 出来ること

- 作者の説明では、生肖・動物・学校名・都市を題材に、宣紙、陶磁器、刺繍、切り紙などをつなぐ映像の分鏡や生成プロンプトを作成できる。既定は16:9、45秒。作例には《见字如面》の9枚のキーフレームと8段階のプロンプトが案内されている。

## 目的・背景

- 異なる素材の質感を動作でつなぐ中国風短編映像の制作を支援する。主役の形を維持したい場合は、触れた紙や糸だけを変化させる方法もREADMEで紹介されている。

## 依存関係

- 自動生成はRenoise MCPを利用する構成。手動制作例ではHappyWanを使用。ローカル合成にはPython 3.10以上、FFmpeg、ffprobeが必要。書道の題字にはPillow、NumPy、Fontconfig、適切な中国語フォントも必要とされる。

## 実行条件

- READMEはCodexとClaude CodeのSkill配置先を案内している。自動生成にはRenoiseへのログインが必要。手動モードではMCPを使わず制作材料を取得できる。外部生成サービスの料金は別途発生する場合がある。OSの対応範囲はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 手動例では《金猪纳福》のK0〜K4画像を保存し、HappyWan 720pで各9秒の5段階を生成する。最初の4段階には隣接する首尾フレームを、最後にはK4のみを指定する。重複フレームを除いて動きに合わせて合成する。自動生成の場合はRenoise MCPを接続し、Skillフォルダをクライアントの技能ディレクトリに配置して会話を開き直す。

## 変更履歴

- 2026-12-22: 初回登録
