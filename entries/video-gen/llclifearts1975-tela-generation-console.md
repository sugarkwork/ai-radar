---
name: "Tela Generation Console"
genre: "video-gen"
url: "https://github.com/llclifearts1975/tela-generation-console"
repo: "llclifearts1975/tela-generation-console"
license: "MIT"
stars: 5
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
forks: 1
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 8284
archived: false
flags: ["unverified"]
risk_notes: "投稿の「VRAM 8GBでも動く」に対し、READMEはVRAM予算8GB固定と記載するが、8GB GPU全般での動作は確認できない。生成品質・速度はtela本体とモデルに依存する。人物固定とQCにはREADME記載の限界がある。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/circlekinakoboo/status/2134519665149796727"]
fetched_at: "2026-12-21T09:00:21.440208+00:00"
---

# Tela Generation Console

## 出来ること

- READMEによると、IN／OUTフレームと参照画像を使った動画生成、人物強化、参照動画1本によるV2V動きトレースに対応する。最大20件のFIFOキュー、音声・効果音指定、Real-CUGANアップスケール、システム監視を備える。絵コンテ、延長・区間結合、QC候補検出と再生成、プロジェクト保存にも対応すると説明されている。人物の完全な同一性やQCによる崩れの断定は保証されない。

## 目的・背景

- ComfyUIのノード配線やtelaのCLIフラグ操作を簡略化するブラウザUI。生成は外部のtela本体が実行する。Sfumato AIとは無関係の独立した非公式プロジェクト。

## 依存関係

- UIはPython標準ライブラリのみでpip不要とREADMEに記載。tela本体、CUDAランタイム、モデル重みは同梱されない。日本語指示から英語プロンプトへの変換には任意でOllamaを利用できる。

## 実行条件

- READMEが挙げるtela配布バイナリの対象はRTX 30／40／50系。RTX 20系はソースビルドが必要で、A100等のsm_80は非対応と記載。生成時間と必要VRAMはサイズ等で変わる。8GBでの全条件の動作保証は確認できない。

対応言語: UIは日本語、英語、簡体字中国語、繁体字中国語、韓国語、スペイン語、フランス語、ドイツ語、ポルトガル語、ロシア語、アラビア語、ヒンディー語。生成指示は日本語から英語への任意変換または英語直接入力。（出典: https://github.com/llclifearts1975/tela-generation-console）
日本語対応: 日本語UI、日本語指示のOllamaによる英語変換、日本語セリフ指定をREADMEが説明。変換精度は使用LLMに依存し、発話時刻は厳密には保証されない。（出典: https://github.com/llclifearts1975/tela-generation-console）

## 最短手順

- 1. 別途tela本体と必要なモデル重みを用意し、モデル一覧を確認する。2. ブラウザUIの01 Inputでモードとフレーム・参照画像を指定する。3. 02 Promptで英語プロンプトを直接入力するか、Ollamaで日本語指示を変換し、内容を確認する。4. サイズ・秒数・シードを設定し、03 Output & QueueのGenerateで投入する。5. 完成カードからプレビューする。添付READMEの範囲ではUI起動コマンドは確認できない。

## 変更履歴

- 2026-12-22: 初回登録
