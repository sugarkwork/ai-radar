---
name: "Claudia — ブラウザー上で動くインタラクティブ3Dポートレート"
genre: "3d-motion"
url: "https://github.com/hidoba/claudia.actor"
repo: "hidoba/claudia.actor"
license: "AGPL-3.0"
stars: 7
language: "JavaScript"
created: "2026-12-27"
updated: "2026-12-31"
forks: 1
open_issues: 0
commits_30d: 39
commit_cadence: "daily"
commits_90d: 39
size_kb: 134200
archived: false
flags: ["unverified"]
risk_notes: "READMEは投稿の「60–75 FPS」および画質評価を裏付けていない。ローカル実行にはWebGPU対応ブラウザー（ハードウェアアクセラレーション有効）、Zig 0.17.1、Node.js 24、Python 3、POSIX shellが必要。再配布時は上流のクレジット表示とリンクを維持する旨の条件がある。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138840139187286114"]
fetched_at: "2027-01-01T08:31:43.444848+00:00"
---

# Claudia — ブラウザー上で動くインタラクティブ3Dポートレート

## 出来ること

- ブラウザー上で操作できる3Dポートレート。ドラッグで視点を回し、ズームやパンができる。ポーズの一時停止・再開、録音済みパフォーマンスの再生・シーク、絞り値・ストランド数・被写界深度・モーションブラーなどの操作を備える。READMEによれば、`claudia`ブランチはキャラクター、顔と上半身のトラッキング動作、ストランドヘア、スタジオカメラを追加している。

## 目的・背景

- David Dalcuの`super-real`をforkした、Zig・WebAssembly・WebGPUによるインタラクティブなポートレート作品。READMEは、オフラインツールで表情制御、MediaPipeランドマーク、手動補正を組み合わせたポーズ列を作成し、ブラウザーで補間すると説明している。投稿者は60–75 FPSや写実性を述べているが、READMEにはその数値・評価の裏付けがない。

## 依存関係

- ローカルビルドにはZig 0.17.1、Node.js 24、Python 3、POSIX shellが必要。実行にはハードウェアアクセラレーションを有効にしたWebGPU対応ブラウザーが必要。

## 実行条件

- README記載の基本手順は、`claudia`ブランチをcloneし、`zig build -Dhair -Dperformance install test`を実行してから、`python3 -m http.server 8000 --bind 127.0.0.1 --directory zig-out/claudia-hair`で配信する。`http://localhost:8000`を開く。WebGPUにはsecure contextが必要で、別端末に配信する場合はHTTPSを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```sh
git clone --branch claudia https://github.com/hidoba/claudia.actor.git
cd claudia.actor
zig build -Dhair -Dperformance install test
python3 -m http.server 8000 --bind 127.0.0.1 --directory zig-out/claudia-hair
```
その後、WebGPU対応ブラウザーで`http://localhost:8000`を開く。

## 変更履歴

- 2027-01-01: 初回登録
