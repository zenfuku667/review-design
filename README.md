# Figma Design Review Project

FigmaMCPを利用してデザインレビューを行い、改善計画を自動生成するプロジェクトです。

## 📁 プロジェクト構成

```
.github/
├── agents/                          # レビューエージェント定義
│   ├── positive-reviewer.agent.md   # 良い点を探すエージェント
│   ├── improvement-reviewer.agent.md # 改善点を探すエージェント
│   └── orchestrator.agent.md        # 統括エージェント
└── copilot-instructions.md          # Figma MCP連携ガイド

docs/
├── improvement-plan.md              # 改善計画テンプレート
└── reviews/                          # レビュー結果保存先
    ├── index.md                      # レビュー一覧（サイトマップ）
    ├── README.md                     # レビュー結果の見方
    └── 2026-02-12-1430.md             # レビュー結果(日付時刻形式)
```

## 🎯 概要

このプロジェクトでは、**3つのエージェント**がチームとなってデザインレビューを行います：

### 1. Positive Reviewer（良い点発見エージェント）

**役割**: 既存デザインの優れている点を評価

- **Designer視点**: 一貫性のあるデザイン、直感的なUX
- **A11y視点**: WCAG準拠、適切なカラーコントラスト
- **Engineer視点**: デザインシステム活用、保守性の高いコード

### 2. Improvement Reviewer（改善点発見エージェント）

**役割**: 改善が必要な課題を発見し、具体的な改善案を提示

- **Designer視点**: ユーザーフロー課題、情報設計の問題
- **A11y視点**: WCAG違反、アクセシビリティ不備
- **Engineer視点**: 技術的負債、パフォーマンス問題、工数見積

### 3. Orchestrator（統括エージェント）

**役割**: 上記2つのエージェント結果を統合し、実行可能な改善計画を策定

- フェーズゲート制で品質担保
- 優先度付け（必須/高/中/低）
- 工数見積（XS/S/M/L/XL）
- 最終レポート出力

## 🚀 使い方

### クイックスタート（最も簡単）

Figma URLを含めてOrchestratorに依頼：

```
@orchestrator このFigmaのデザインをレビューして！
@https://www.figma.com/design/xxx?node-id=123-456
```

または、直接URLを渡す：

```
@orchestrator https://www.figma.com/design/QU9gDqmGnegaJ2jnu46s8u/ARMS_2026?node-id=6330-10810
```

**Orchestratorが自動実行する内容**：

1. ✅ Figmaデータ取得（design_context + screenshot + metadata）
2. ✅ positive-reviewerサブエージェント呼び出し（良い点を収集）
3. ✅ improvement-reviewerサブエージェント呼び出し（改善点を収集）
4. ✅ フェーズゲート（1-4）で品質チェック
5. ✅ `docs/reviews/yyyy-mm-dd-hhmm.md` を生成
6. ✅ `docs/reviews/index.md` の一覧テーブルを更新

### レビュー結果の保存

レビュー結果は日付時刻形式で`docs/reviews/`フォルダに保存されます：

- `docs/improvement-plan.md`: テンプレート（編集禁止）
- `docs/reviews/2026-02-12-1430.md`: レビュー結果（2026年2月12日 14:30実施）
- `docs/reviews/index.md`: 全レビュー一覧（サイトマップ）
- `docs/reviews/README.md`: レビュー結果の見方

### 個別エージェントの実行

必要に応じて、各エージェントを個別に実行できます：

```
# 良い点のみ確認
@positive-reviewer このデザインの優れている点を教えてください。

# 改善点のみ確認
@improvement-reviewer このデザインの改善点を教えてください。
```

### 改善計画の確認

生成された `docs/reviews/yyyy-mm-dd-hhmm.md` を確認：

- 🎯 **現状サマリー**: 強みと課題の概要
- 🚨 **課題一覧**: 優先度順（必須/高/中/低）
- 💡 **改善案詳細**: 各課題の具体的な解決策
- ♿ **アクセシビリティ監査**: WCAG 2.2 AA準拠状況
- 📈 **期待される成果**: 定量・定性的効果

## 📊 フェーズゲート制プロセス

Orchestratorは以下のフェーズゲートで品質を担保します：

```
Phase 1: 現状分析と課題収集
  ↓ 🚦 Gate 1: サブエージェント完了・仮定明記・重複統合
Phase 2: 優先度付けと課題整理
  ↓ 🚦 Gate 2: 全課題に優先度付与・矛盾解消
Phase 3: 改善案の具体化と相互レビュー
  ↓ 🚦 Gate 3: 全改善案に工数・期待効果記載・必須指摘解消
Phase 4: 品質チェック
  ↓ 🚦 Gate 4: Designer/A11y/Engineerチェック全パス
Phase 5: 最終レポート出力
```

## 🎨 Figma MCPツールの活用

エージェントは以下のFigma MCPツールを使用します：

| ツール               | 用途                           |
| -------------------- | ------------------------------ |
| `get_design_context` | ノード構造・スタイル情報を取得 |
| `get_screenshot`     | ビジュアル参照を取得           |
| `get_metadata`       | ページ全体の構造を把握         |
| `get_variable_defs`  | デザイントークンを取得         |

## 📝 改善計画の構成

生成される `docs/reviews/yyyy-mm-dd-hhmm.md` の構成：

```markdown
# ウェブサイト改善計画

## 📋 仮定一覧

[分析時の前提条件と影響度]

## 📊 現状サマリー

### 強み（Positive Review）

### 課題（Improvement Review）

## 🚨 課題一覧（優先度順）

### 必須（Critical）

### 高（High）

### 中（Medium）

### 低（Low）

## 💡 改善案詳細

[各課題の具体的な改善策]

- デザイナー視点
- アクセシビリティ視点
- エンジニア視点（実装難易度：簡単/普通/難しい）

## ♿ アクセシビリティ監査結果

[WCAG 2.2 AA準拠状況]

## 📈 期待される成果

[ユーザビリティ・アクセシビリティの定量・定性的成果]

## ⚠️ リスクと未解決課題

## 📚 参考資料
```

**注意**: テンプレート（`docs/improvement-plan.md`）を編集することで、今後のレビュー出力フォーマットをカスタマイズできます。

## 🔧 カスタマイズ

### エージェントの調整

各エージェントファイル（`.github/agents/*.agent.md`）を編集して、以下をカスタマイズできます：

- 評価基準の追加・変更
- 出力フォーマットの調整
- 使用するFigma MCPツールの選択
- チェック項目の追加

### 優先度基準の変更

`improvement-reviewer.agent.md` の Phase 1 で定義されている優先度基準を調整：

```markdown
- **必須（Critical）**: WCAG違反、重大なUX阻害、セキュリティ問題
- **高（High）**: ユーザー体験に明確な悪影響
- **中（Medium）**: 改善すれば体験向上
- **低（Low）**: Nice to have、将来的な改善候補
```

### 実装難易度基準

エンジニア視点では以下の実装難易度で評価します：

- **簡単**: 文言の修正やクラスの変更で対応可能
- **普通**: 外部パッケージの利用が必要
- **難しい**: 外部連携（GCP、Firebaseなど）が必要

## ✅ エージェントの品質基準

### Positive Reviewer

- ✅ 事実ベースの評価（測定可能な基準）
- ✅ 具体性（なぜ良いか明確に）
- ✅ 再現性（他メンバーが再評価可能）
- ✅ エビデンス添付（スクリーンショット・コード）

### Improvement Reviewer

- ✅ 建設的な批判（問題+解決案セット）
- ✅ 優先度の明確化（全課題に付与）
- ✅ 実行可能性（現実的な改善案）
- ✅ 定量化（改善効果を数値で表現）

### Orchestrator

- ✅ ゲート管理（各フェーズで品質基準充足）
- ✅ エビデンスベース（判断にスクリーンショット添付）
- ✅ 実行可能性（机上の空論を避ける）
- ✅ 透明性（仮定・制約・リスクを明記）

## 🚫 禁止事項

### Positive Reviewer

- ❌ 改善提案を含める
- ❌ 曖昧な賞賛（「きれい」「良い感じ」）
- ❌ エビデンスなしの評価

### Improvement Reviewer

- ❌ 良い点を記載する
- ❌ 優先度なしの課題列挙
- ❌ 抽象的な指摘のみ
- ❌ 工数見積なしの提案

### Orchestrator

- ❌ サブエージェント実行なしに独自分析
- ❌ ゲートチェックをスキップ
- ❌ 仮定を隠す・曖昧にする

## 📚 関連ドキュメント

- [Figma MCP連携ガイド](.github/copilot-instructions.md) - デザイントークン、Tailwind v4、カラーシステム
- [WCAG 2.2 クイックリファレンス](https://www.w3.org/WAI/WCAG22/quickref/)
- [WebAIM コントラストチェッカー](https://webaim.org/resources/contrastchecker/)

## 💡 使用例

### 例1: 全体レビュー

```
@orchestrator
このリポジトリの既存ウェブサイトを3人のエージェントチームでレビューし、
改善計画を docs/improvement-plan.md に作成してください。
Figmaノード: [node-id]
```

### 例2: 特定ページのみレビュー

```
@orchestrator
トップページ（Figma node-id: 123:456）のみをレビューして、
Quick Winの改善案を優先してください。
```

### 例3: アクセシビリティフォーカス

```
@improvement-reviewer
このページのWCAG 2.2 AA準拠状況を監査し、
必須対応が必要な項目を優先度順にリストアップしてください。
```

### 例4: 既存の強みを活かす

```
@positive-reviewer
このデザインシステムで特に優れている実践を特定し、
他のページにも展開すべき要素を提案してください。
```

## 🔄 レビューサイクル

1. **初回レビュー**: 現状分析と改善計画策定 → `docs/reviews/2026-02-12-1430.md`
2. **効果測定**: 定量・定性的な成果を確認
3. **次回レビュー**: 新たな課題発見と計画更新 → `docs/reviews/2026-03-15-1000.md`

**レビュー履歴の確認**:

- 📋 [docs/reviews/index.md](docs/reviews/index.md) - 全レビュー一覧（サイトマップ）
- 📖 [docs/reviews/README.md](docs/reviews/README.md) - レビュー結果の見方

---

**作成日**: 2026年2月11日  
**エージェントバージョン**: 1.0.0
