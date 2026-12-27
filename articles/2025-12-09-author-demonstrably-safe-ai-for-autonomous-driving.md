---
name: "Demonstrably Safe AI For Autonomous Driving"
genre: "article"
url: "https://waymo.com/blog/2025/12/demonstrably-safe-ai-for-autonomous-driving/"
published: "2025-12-09"
flags: ["unverified"]
risk_notes: "安全性や性能の説明はWaymoによる記述。独立した実機検証や第三者評価として確認したものではなく、記事の適用範囲と主張の妥当性は別途確認が必要。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Romka2x/status/2131531491469336668"]
fetched_at: "2026-12-27T15:16:57.107361+00:00"
---

# Demonstrably Safe AI For Autonomous Driving

## テーマ

- Waymoの自動運転AIを構成するFoundation Model、Driver、Simulator、Criticと、それらを用いた学習・評価・改善の仕組み。

## 著者の主張

- Waymoは、カメラ・LiDAR・レーダーを扱うSensor Fusion Encoderと、複雑な意味理解を担うDriving VLMを含むFoundation Modelを説明している。大規模なTeacherモデルを蒸留して車載推論向けのStudentモデルを作り、Driverの軌跡を別の車載検証層で確認するという。SimulatorとCriticを用いるシミュレーション内の学習・評価に加え、実走行ログから課題を抽出し、代替行動を学習データ化してシミュレーションで再評価する改善サイクルも述べている。これらの機能・効果の説明はWaymo自身の記述。

## 裏取り・注意点

- 記事には構成要素と処理の説明、シミュレーション例があるが、モデル重みや再現可能な実装手順は掲載されていない。安全性・性能に関する評価はWaymoによる主張であり、独立した実測結果として扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Waymo公式ブログ「Demonstrably Safe AI For Autonomous Driving」。公開日: 2025-12-09。

## 変更履歴

- 2026-12-27: 初回登録
