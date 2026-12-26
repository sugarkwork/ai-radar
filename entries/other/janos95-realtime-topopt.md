---
name: "Realtime topology optimization"
genre: "other"
url: "https://github.com/Janos95/realtime-topopt"
repo: "Janos95/realtime-topopt"
stars: 8
forks: 1
open_issues: 0
size_kb: 10822
language: "C++"
created: "2026-12-08"
updated: "2026-12-26"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132143518089171127"]
fetched_at: "2026-12-26T23:26:49.056216+00:00"
---

# Realtime topology optimization

## 出来ること

- READMEによると、2D・3Dのデモで荷重や形状を操作し、構造の変化を確認できる。両方とも同じソルバーをブラウザー上のWebGPUで実行する。2Dデモと3Dデモがあり、ネイティブウィンドウ向けの実行方法も掲載されている。

## 目的・背景

- 位相場を使った構造最適化を、デッキやロボットアームの形状を動かしながら操作するプロジェクト。READMEは目的関数にコンプライアンス、材料コスト、Modica–Mortola境界ペナルティを組み合わせると説明している。

## 依存関係

- Linuxのネイティブビルド手順では、`cpp/tools/fetch_deps.sh dawn ninja glfw`でDawn、Ninja、ローカルのGLFWを取得する。Web版のビルド手順として`cpp/tools/build_web.sh`も記載されている。

## 実行条件

- WebデモはWebGPUを使う。READMEにはリポジトリのルートをHTTPサーバーで配信し、`localhost:8000/3d.html`を開く方法がある。ネイティブ版の手順はLinux向け。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のLinuxネイティブ手順：`cpp/tools/fetch_deps.sh dawn ninja glfw`を実行し、`cmake -S cpp -B cpp/build/native -G Ninja -DCMAKE_MAKE_PROGRAM=$PWD/cpp/third_party/tools/ninja`、`cmake --build cpp/build/native`の順に実行する。続けて`cpp/build/native/apps/glfw/topopt_window --scene footbridge --n 256`で起動する。操作は`1`〜`4`でシーン切替、`G`でグリッドサイズ変更、`Space`で一時停止、`R`で再起動。

## 変更履歴

- 2026-12-26: 初回登録
