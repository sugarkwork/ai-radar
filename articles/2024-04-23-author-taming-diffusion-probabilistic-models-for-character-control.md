---
name: "Taming Diffusion Probabilistic Models for Character Control"
genre: "3d-motion"
url: "https://aiganimation.github.io/CAMDM/"
published: "2024-04-23"
flags: ["unverified"]
risk_notes: "リアルタイム性や60 fps超などの性能・品質は著者らの報告であり、独立した実機検証ではない。READMEではRTX 3060・既定設定で60 fps超とするが、ここでは再現性を確認していない。カスタムキャラクター向けのリギング・リターゲット手順は追加文書待ちと記載されている。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2134076254546522608"]
fetched_at: "2026-12-23T01:54:28.831528+00:00"
---

# Taming Diffusion Probabilistic Models for Character Control

## テーマ

- CAMDM（Conditional Autoregressive Motion Diffusion Model）による対話型キャラクター移動アニメーション生成。過去のポーズとユーザーの制御入力を条件に、将来の動作を生成する研究プロジェクト。

## 著者の主張

- 著者らの説明では、条件を個別のトークンとして扱う設計、過去動作に対するclassifier-free guidance、予測した将来軌跡の拡張を採用。アブレーションでは、multi-tokenを外すとアーティファクトが増え制御性が下がり、スタイルラベルへのguidanceでは過去動作へのguidanceよりスタイル遷移が劣ると報告している。公式READMEにはUnityデモの操作としてWASD移動、Fで向き固定モード切替、QEで向き調整、J/Lでスタイル切替、左Shiftで走行とある。READMEはPyTorch学習部とUnity推論部を案内し、学習済みチェックポイントをONNXへ変換してUnityに読み込み、ONNXとモデル設定JSONを使う手順を示す。READMEによると例はMixamoのY-BotとMixamo骨格にリターゲットした100STYLEデータを使う。

## 裏取り・注意点

- 公式プロジェクトページで手法とアブレーションの説明を確認し、公式リポジトリREADMEでデモ操作、学習・推論の流れ、例のキャラクターとデータ、ライセンスを照合した。ページは入力操作に対するリアルタイム生成や自然なスタイル遷移を著者らの成果として説明する。READMEは論文でRTX 3060・既定設定時に60 fps超を得たと記載するが、今回、配布デモの実行や性能の独立測定はしていない。カスタムキャラクターとモーションのリギング・リターゲット手順はREADME上で追加文書待ち。UnityコードはGPL-3、その他のソースコードはApache License 2.0とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページ: https://aiganimation.github.io/CAMDM/ ／ 公式リポジトリREADME: https://github.com/AIGAnimation/CAMDM

## 変更履歴

- 2026-12-23: 初回登録
