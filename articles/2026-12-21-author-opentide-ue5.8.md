---
name: "OpenTide UE5.8用の水と泡のプラグイン"
genre: "article"
url: "https://vfx-desk.com/articles/opentide"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "記事は配布資料の説明や作者の報告を紹介している。記事内でもプラグインの導入・描き出しは未実施とされており、実用性と再現性は独立確認されていない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/VFXDESK/status/2136326475762876645"]
fetched_at: "2026-12-25T14:43:15.888819+00:00"
---

# OpenTide UE5.8用の水と泡のプラグイン

## テーマ

- Unreal Engine 5.8用の水プラグインOpenTideについて、砂浜の作例を組み立てる手順、泡の量の調整、Level Sequenceに沿った航跡の設定を解説する記事。

## 著者の主張

- 記事は、ビルド済みZIPをプロジェクトのPluginsに配置してプラグインを有効化し、Tools > OpenTide > Build shore exampleから砂浜を作る手順を紹介する。泡の量はOT_FOAM_AMOUNTで調整でき、値を小さくすると泡が増えると説明。エディタで波を動かすにはSimulateを使い、Movie Render Queueで描き出す際は最初の3秒を外すとしている。航跡については、シーケンス内のアクターの移動経路を使う方法と、材質・時間トラックを別途用意する点を解説している。

## 裏取り・注意点

- 記事には具体的な手順と設定例があり、技術ナレッジとして採用。記事の記述では、作者が動作確認したのは16GB GPU搭載PC 1台で、記事執筆側はプラグインの導入と描き出しを行っていない。砂浜では遠方の縞や約10秒以降の泡の劣化、航跡では泡の端の切れやモーションブラーの問題が挙げられている。これらは記事および作者の報告として扱い、独立した実機検証結果とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- VFX DESK「OpenTide UE5.8用の水と泡のプラグイン」 https://vfx-desk.com/articles/opentide

## 変更履歴

- 2026-12-25: 初回登録
