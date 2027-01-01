---
name: "RenderPass Pro 1.3でUE5の選択アクターを透過レイヤーに分け、After Effects・Nukeへ送る手順"
genre: "article"
url: "https://vfx-desk.com/articles/yt-w-asle9y9ls"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "MRG Object LayersはFabの商品ページでベータ扱いです。個別アクターを透過レイヤー化するObject Layersの説明はFabの商品説明に見当たらず、記事が参照する作者動画に基づきます。プラグインの実機導入・書き出し結果、および髪・半透明・強いモーションブラーを含む対象での挙動は未確認です。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/VFXDESK/status/2138771193201389715"]
fetched_at: "2027-01-01T07:43:30.874997+00:00"
---

# RenderPass Pro 1.3でUE5の選択アクターを透過レイヤーに分け、After Effects・Nukeへ送る手順

## テーマ

- UE5用プラグイン RenderPass Pro 1.3 の Object Layers 機能を使い、選択アクターを個別またはグループの透過レイヤーとして書き出し、After Effects・Nukeで合成する手順。

## 著者の主張

- 記事が紹介する作者動画では、プロジェクト設定で Alpha Output と Support Primitive Alpha Holdout (Deferred) を有効にして再起動し、アクターを選択してRenderPass ProのMRGモードで Split Selected / Group Selected / Exclude を選び、Send to MRQ後にRender (Local)で書き出す。Open Graphから自動生成されたMRGグラフを開いて編集できると説明。出力は16-bit EXRとされる。Fabの商品ページではUE 5.1〜5.8、Windows 10/11 64-bit、必要なUEプラグイン5種を掲載し、MRG対応をベータと記載。

## 裏取り・注意点

- 記事の公開日は2026-12-22。Fabの公式商品ページで対応版、Windows条件、依存プラグイン、MRGベータ表記を確認。Object Layersの個別機能・具体手順は商品ページに明記されておらず、記事が参照する作者動画の説明に基づく。記事執筆者による導入・書き出しは未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- VFX DESK記事: https://vfx-desk.com/articles/yt-w-asle9y9ls
Fab公式商品ページ: https://www.fab.com/listings/c5394994-45ca-4e85-9ea0-66fac8afd7ee

## 変更履歴

- 2027-01-01: 初回登録
