---
name: "open-exercises-3d"
genre: "3d-motion"
url: "https://github.com/yupipi93/open-exercises-3d"
repo: "yupipi93/open-exercises-3d"
license: "CC-BY-SA-4.0"
stars: 74
language: "Python"
created: "2026-12-29"
updated: "2026-12-29"
forks: 10
open_issues: 3
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 85202
archived: false
flags: ["unverified"]
risk_notes: "README記載の数値・機能・利用条件は作者の説明で、独立した実測は未確認。筋肉のgroups/sharesはREADMEで「このプロジェクト独自の推定で、測定値ではない」とされる。フランス語・ドイツ語など機械生成の文章はネイティブ確認済みではない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/aiaicreate/status/2138239501705326629"]
fetched_at: "2026-12-31T06:43:11.126293+00:00"
---

# open-exercises-3d

## 出来ること

- READMEでは、549種の運動データ、547種分の画像、514種のアニメーション、筋肉情報、類似・代替運動へのリンクを提供すると説明。JSONには名前、手順、器具、部位、運動種別、画像パスなどを含む。

## 目的・背景

- 同じ人体モデル・照明・視点選択で運動画像を揃え、透明背景で明暗どちらの背景にも使えると作者が説明。画像はポーズ付き解剖モデルからプログラムで描画し、画像生成モデル由来ではないとの記載がある。

## 依存関係

- READMEに、利用時のインストールやAPIキーは不要と記載。CDN上のJSON、GitHub Raw、画像ファイルを取得して使う例が示されている。

## 実行条件

- READMEの例では、JavaScriptのfetch、curl、またはPython標準ライブラリurllib.requestでデータを取得する。ローカル実行環境のOS条件はREADMEに記載なし。

対応言語: READMEでは合計22言語の名前・手順・説明データを記載。英語、スペイン語、フランス語、ドイツ語、イタリア語、ポルトガル語のほか、アラビア語、チェコ語、ギリシャ語、ペルシャ語、ヘブライ語、ヒンディー語、クロアチア語、インドネシア語、韓国語、オランダ語、ポーランド語、ロシア語、スウェーデン語、トルコ語、ウクライナ語、中国語。言語ごとに収録項目数は異なる。（出典: https://github.com/yupipi93/open-exercises-3d）
日本語対応: READMEの22言語一覧に日本語はなく、日本語対応を確認できない。記載のないことのみから非対応とは断定しない。（出典: https://github.com/yupipi93/open-exercises-3d）

## 最短手順

- JavaScript例: `const base = 'https://cdn.jsdelivr.net/gh/yupipi93/open-exercises-3d@1.2.0/'; const { exercises } = await (await fetch(base + 'data/exercises.json')).json();`。個別運動JSONや画像は同じbase配下のパスから取得できる。

## 変更履歴

- 2026-12-31: 初回登録
