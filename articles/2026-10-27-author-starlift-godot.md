---
name: "Starlift：実プレイヤーのデータでGodotゲームを計測・改善した事例"
genre: "article"
url: "https://www.glitchless.gg/starlift-case-study.html"
published: "2026-10-27"
flags: ["unverified"]
risk_notes: "本記事はGlitchlessの開発チームが自社サービスを自社ゲームで評価した報告で、独立レビューではない。数値・改善結果は記事内の報告として扱い、独立した再現確認はしていない。記事はGodot 4.7.2でiPhoneのUIが欠ける問題も報告しており、Shader Baker利用時は新規インストール相当の実機確認を勧めている。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132596501792931861"]
fetched_at: "2026-12-26T12:53:22.302982+00:00"
---

# Starlift：実プレイヤーのデータでGodotゲームを計測・改善した事例

## テーマ

- Godot製モバイルゲームStarliftにGlitchlessを導入し、実プレイヤーのセッション情報をMCP経由で調査して変更を確認した一週間の事例。チュートリアル離脱、Android端末のフレーム時間、初回起動時のシェーダーコンパイルを扱う。

## 著者の主張

- 著者の報告では、チュートリアルをスキップした25セッション中6件がゲームを開始せず離脱したため、スキップ時にQuick Playを開始する変更を行い、その後スキップした37件中36件がプレイした。また、低速GPU向けの軽量表示でGalaxy A15のHome画面が17 fpsから53 fpsになり、Shader Bakerにより初回起動時間が短縮したという。これらは記事著者による自社ゲームの観測・報告である。

## 裏取り・注意点

- 記事には具体的なexport設定例がある。Android向けでは`shader_baker/enabled=true`、iOS向けはGodot 4.7.2で新規インストール時にUI表示が欠けたとして無効化している。著者は、`--headless` exportではrendererがなくシェーダーが焼かれず、エラーも出ないと報告し、Shader Bakerを使う場合はshader cacheを消した新規インストール相当の実機で全画面を確認するよう勧めている。記事の計測・不具合報告は独立検証済みではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Glitchless team, “Starlift: instrument, collect, improve, on a game with real players”](https://www.glitchless.gg/starlift-case-study.html)（2026-10-27公開、2026-10-29更新）。

## 変更履歴

- 2026-12-26: 初回登録
