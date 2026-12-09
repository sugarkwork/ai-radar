---
name: "Atomic Chat"
genre: "model-serving"
url: "https://github.com/AtomicBot-ai/Atomic-Chat"
repo: "AtomicBot-ai/Atomic-Chat"
license: "unknown"
stars: 2502
language: "TypeScript"
created: "2026-03-31"
updated: "2026-12-08"
forks: 303
open_issues: 118
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1598396
archived: false
flags: ["unverified"]
risk_notes: "投稿者の速度・精度・他GPUとの比較は独立検証されていない。READMEでQwen 4 35B-A3Bの対応や投稿の具体的なベンチマーク条件は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/NFT_Chen/status/2130047996608081932"]
fetched_at: "2026-12-09T01:31:42.489039+00:00"
---

# Atomic Chat

## 出来ること

- 公式READMEによると、Hugging FaceのオープンウェイトLLMをローカルで実行でき、llama.cppやatomic-engineなど複数の推論エンジンを利用できる。OpenAI互換のローカルAPIも提供する。

## 目的・背景

- ローカル環境でモデルを動かすチャットアプリおよびエージェント向け推論エンジンとして説明されている。

## 依存関係

- READMEにはNode.js 20以上の表示がある。デスクトップ版はTauri製と記載されている。

## 実行条件

- READMEに記載されたデスクトップ配布対象はmacOS（Universal）、Windows（x64）、Linux（AppImage）で、Linux向けにapt、dnf、AURの案内もある。推論エンジンごとのOS・ハードウェア条件はREADMEの表に記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のAPI利用手順: アプリでモデルを読み込み、OpenAI互換サーバーを使う。curlまたはPythonのOpenAI SDKで、読み込んだモデルIDを指定してチャット補完を呼び出す。サーバーは既定で127.0.0.1にバインドされ、LAN公開にはhostを0.0.0.0に設定する。

## 変更履歴

- 2026-12-09: 初回登録
