---
name: "WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction"
genre: "article"
url: "https://arxiv.org/html/2612.15307v1"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "30 FPS超、複数参加者間の一貫性、実時間編集などの性能・効果は論文著者の報告であり、独立した実機検証は未確認。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2138704994086113572"]
fetched_at: "2027-01-01T07:29:17.504282+00:00"
---

# WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction

## テーマ

- 写真・単眼動画・自然言語などから、物理状態を持ち継続編集できる3Dシーンを構成し、シミュレーション状態とニューラルレンダリングを連携させるWorldScape 3.0の研究論文。Unreal Engineのデータ収集、実動画からの編集可能なシーン再構成、実時間ストリーミング、複数視点・複数参加者向けの構成を扱う。

## 著者の主張

- 著者らは、版管理されたScene IRを物理状態の基準とし、深度・法線・可視性などをニューラルレンダラーに渡す構成を提示している。論文では、同一のシミュレーション状態を維持しながら視点ごとの描画を並列化し、実時間の編集や関節追加を行えると報告。また、著者らの設定でストリーミングレンダラーが30 FPSを超えたと述べている。これらは論文中の著者報告である。

## 裏取り・注意点

- 本文には手順の説明があり、たとえばUnreal Engine側のカメラ・物体変換・骨格姿勢を簡略化シーンへ同期し、フレーム番号・シミュレーション時刻・スナップショットIDで対応付ける方法や、単眼動画のカメラ経路・シーン配置・動く対象を再構成し、元フレームに対応するシーンを出力する方法が記載されている。性能値や一貫性などの効果は著者の報告として扱う。独立した再現・実機検証は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction（arXiv:2612.15307v1）。本文の公開日は2026-12-09。

## 変更履歴

- 2027-01-01: 初回登録
