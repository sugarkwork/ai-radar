---
name: "Docker AgentでRapid-MLXを使う"
genre: "article"
url: "https://docker.github.io/docker-agent/providers/rapid-mlx/"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "投稿者が述べた「約3秒」は独立測定で未確認。Docker公式ページはRapid-MLXのローカル推論と接続手順を説明するが、この速度値は確認していない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/rapidmlx/status/2125939673621315956"]
fetched_at: "2026-12-31T13:30:36.031689+00:00"
---

# Docker AgentでRapid-MLXを使う

## テーマ

- Apple Silicon上でRapid-MLXが提供するローカルMLXモデルを、Docker Agentのカスタムprovider定義から利用する手順。

## 著者の主張

- 投稿者は、Docker Agentの公式ドキュメントにRapid-MLXが掲載され、Dockerコンテナからホスト上のMLXモデルを利用できると紹介し、Qwen3.5-4B・M3 Ultraで起動から応答まで約3秒だったと述べている。速度値は投稿者の報告であり、独立測定ではない。

## 裏取り・注意点

- Docker公式ページにはRapid-MLXのインストール、モデルサーバー起動、OpenAI互換provider設定、Keychainを使うAPIキー設定、Docker Desktopからhost.docker.internal経由で接続する手順がある。Apple Silicon Macが必要で、モデルのダウンロードにはネットワーク接続が必要。モデル取得後の推論はローカルで実行されると説明されている。コンテナ接続例ではホストへのバインドとtrusted-hosts設定が必要。実機での再現性や投稿者の速度値は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Docker公式Rapid-MLX providerガイド: https://docker.github.io/docker-agent/providers/rapid-mlx/ 。公式リポジトリのPRで、このガイドが2026-11-25にmainへマージされたことを確認: https://github.com/docker/docker-agent/pull/4660 。

## 変更履歴

- 2026-12-31: 初回登録
