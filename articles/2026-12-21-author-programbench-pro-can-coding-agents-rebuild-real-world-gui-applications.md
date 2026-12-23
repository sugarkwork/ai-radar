---
name: "ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?"
genre: "article"
url: "https://arxiv.org/abs/2612.33947"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "ベンチマークの設計・実験結果は論文著者の報告。独立した再現・検証は未確認。公開リポジトリのREADMEには実行手順があるが、この登録対象は論文記事。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/EinsiaAI/status/2135382351488364830"]
fetched_at: "2026-12-23T03:21:27.284076+00:00"
---

# ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?

## テーマ

- コーディングエージェントが、稼働中の実アプリを観察して完全なアプリケーションを再構築できるかを評価する ProgramBench Pro の論文。対象はフルスタックWeb、ブラウザフロントエンド、デスクトップ文書、デスクトップメディア、ターミナルTUIの37アプリ。

## 著者の主張

- 論文著者は、エージェントに参照アプリをブラックボックス経由で探索させ、ソースコード・機能一覧・隠しテストを与えず8時間以内に独立実装させる評価方法を提示している。各エピソードは一連の利用シナリオで、フロントエンドはエージェント型検証器、バックエンドは決定的スクリプトで確認し、全チェックポイント通過時のみ成功とする。著者の報告では11モデルの21構成を評価し、最高スコアは69.1、最良構成でも35未満のモデルが7つだった。これらは論文著者による実験結果の報告であり、独立実測として扱わない。

## 裏取り・注意点

- arXivの論文ページで2026-12-21の投稿日と要旨を確認。論文には評価の目的、制約、エピソード採点方法が記載されており、記事自体が手法の出典となる。Einsiaの公開GitHub READMEも確認し、実行例・環境要件（Linux x86_64、Python 3.12以上、Docker Engine 23以上等）とベンチマークコード／文書のApache-2.0ライセンスを記載している。READMEは別の配布物資料として照合したもので、この論文記事の対象とは区別する。独立した再現性・実用性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文: https://arxiv.org/abs/2612.33947
公式リポジトリ README（実行条件・ライセンス照合用）: https://github.com/Einsia/ProgramBench-Pro

## 変更履歴

- 2026-12-23: 初回登録
