# AI履歴書分析 & Notion自動連携ワークフロー

本プロジェクトは、n8nを活用してフォームから送信された履歴書データをGoogle Gemini AIで分析し、その結果を自動的にNotionデータベースへ集約する自動化システムです。

## 🛠 機能概要
- **フォーム連携**: 専用フォームからテキスト形式の履歴書を受付
- **AI分析 (Gemini 1.5 Flash)**: 氏名、保有スキル、ランク付け、要約、返信メール下書きを自動生成
- **Notion連携**: 分析結果を構造化データとしてデータベースに自動保存

## ⚠️ コンプライアンス & 免責事項
- **個人情報の取り扱い**: 本ワークフローはGoogle AI APIを利用しています。API経由のデータはモデルの学習に利用されない規約となっていますが、利用にあたっては各組織のセキュリティポリシーに従ってください。
- **判断の補助**: 本ツールによるAIの評価は補助的なものです。最終的な採用判断は必ず人間が行ってください。
- **データ管理**: Notionおよびn8nのアクセス権限は、適切に管理（制限）してください。

## 🍎 テスト用サンプルデータ（架空）
本リポジトリでは、以下の架空データを用いて動作検証を行っています。
- **氏名**: りんごさん
- **保有資格**: りんご検定1級、蜜判別スペシャリスト
- **スキル**: 高速皮むき、アップルパイ理論、果樹園マネジメント

## ライセンス
MIT License

## Compliance / Privacy / Ethics
- This repository is provided as a sample/portfolio.
- Do not process personal/confidential data without proper authorization and consent.
- Review docs/DATA_HANDLING.md and docs/ETHICS.md before any real-world use.
