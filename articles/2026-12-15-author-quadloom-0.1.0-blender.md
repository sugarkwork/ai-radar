---
name: "QuadLoom 0.1.0：エージェントによるBlender四角面リトポロジー"
genre: "article"
url: "https://3dnchu.com/archives/quadloom-0-1-0/"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "手順と効果は記事および公式資料の記載に基づく。この記事の手順による実用性・再現性は独立確認していない。記事掲載のBlender 3.6以降、Python 3.10以降、Claude CodeまたはCodexという要件、および任意ゲートウェイの説明は公式READMEと一致。READMEではWindowsの対応を確認できず、OS条件は不明。"
type: "article"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/ymt3d/status/2132816468719075646"]
fetched_at: "2026-12-16T01:40:23.931461+00:00"
---

# QuadLoom 0.1.0：エージェントによるBlender四角面リトポロジー

## テーマ

- QuadLoomの手法と、Claude CodeまたはCodexからBlenderを操作する実装を紹介する記事。記事によると、AIエージェントがエッジフローを計画し、部位ごとに四角面メッシュを構築する。

## 著者の主張

- 記事の説明では、入力メッシュのレンダリング上に画像生成モデルがエッジフローの下描きを行い、それを基にループ位置や構築順を計画する。LLMエージェントは押し出しやブリッジなどを使って部位ごとにメッシュを構築し、別エージェントと自動チェックで結果を確認する。記事は、Blender 3.6以降、Python 3.10以降、Claude CodeまたはCodexを要件として挙げ、画像モデルの下描きなどには別途ゲートウェイ設定が必要と説明している。これらは記事および作者側の機能説明であり、独立した動作確認ではない。

## 裏取り・注意点

- 公式GitHub READMEでも、Blender 3.6以降、Python 3.10以降、Claude CodeまたはCodexという要件、基本利用時にAPIキー不要で任意のOpenAI互換ゲートウェイを追加できること、MITライセンスを確認。READMEの導入例は `git clone https://github.com/AidenZhao/QuadLoom.git`、`cd QuadLoom`、`python3 install.py --claude`（Codexの場合は `--codex`）。入力形式はOBJ、FBX、GLB、glTF、PLY、STL、出力は `retopo.obj` と記載されている。READMEはWindows対応を明記していない。記事が紹介する論文の比較結果は著者らの報告として扱い、独立実測と混同しない。この記事の手順を使った実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（公開日・手法・要件・ゲートウェイの説明）：https://3dnchu.com/archives/quadloom-0-1-0/
公式README（要件・導入・入出力・機能・ライセンス）：https://github.com/AidenZhao/QuadLoom
公式論文（手法と著者らの実験報告）：https://arxiv.org/abs/2612.09587

## 変更履歴

- 2026-12-16: 初回登録
