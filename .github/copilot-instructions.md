# Figma Design Review Project - Copilot Instructions

このドキュメントは、**Figma MCPサーバーを使用してデザインレビューを行い、改善計画を策定する**プロジェクトのガイドラインです。

## 🎯 プロジェクト概要

このプロジェクトでは、**3つの専門エージェント**がチームとなってウェブサイトのデザインをレビューし、実行可能な改善計画を自動生成します。

### 🤖 エージェント構成

#### 1. **Positive Reviewer** `.github/agents/positive-reviewer.agent.md`

**役割**: 既存デザインの**優れている点**を発見し評価

- 【Designer】視点: 一貫性のあるデザイン、直感的なUX
- 【A11y】視点: WCAG 2.2 AA準拠、適切なカラーコントラスト
- 【Engineer】視点: デザインシステム活用、保守性の高いコード

**出力**: 継続すべき良い実践のリスト

#### 2. **Improvement Reviewer** `.github/agents/improvement-reviewer.agent.md`

**役割**: **改善が必要な課題**を発見し、具体的な改善案を提示

- 【Designer】視点: ユーザーフローの課題、情報設計の問題
- 【A11y】視点: WCAG違反、アクセシビリティ不備
- 【Engineer】視点: 技術的負債、パフォーマンス問題、工数見積（XS/S/M/L/XL）

**出力**: 優先度付き（必須/高/中/低）の課題リストと改善案

#### 3. **Orchestrator** `.github/agents/orchestrator.agent.md`

**役割**: 上記2つのエージェント結果を統合し、実行可能な改善計画を策定

- フェーズゲート制（Phase 1-4）で品質担保
- 優先度判定（ユーザー影響度 × 改善コスト）
- 改善ロードマップ作成（Quick Win / 短期 / 中期）

**出力**: `docs/improvement-plan.md`（実行可能な改善計画書）

---

## 🚀 使い方

### クイックスタート

Figma URLを含めてOrchestratorに依頼：

```
@orchestrator このFigmaのデザインをレビューして！
@https://www.figma.com/design/xxx?node-id=123-456
```

または、直接URLを渡す：

```
@orchestrator https://www.figma.com/design/QU9gDqmGnegaJ2jnu46s8u/ARMS_2026?node-id=6330-10810
```

Orchestratorが自動的に以下を実行：

1. ✅ Figmaデータ取得（design_context + screenshot + metadata）
2. ✅ positive-reviewerで良い点を収集
3. ✅ improvement-reviewerで改善点を収集
4. ✅ フェーズゲート（Phase 1-4）で品質チェック
5. ✅ 改善計画を生成

Orchestratorが自動的に以下を実行：

1. ✅ positive-reviewerで良い点を収集
2. ✅ improvement-reviewerで改善点を収集
3. ✅ フェーズゲート（Phase 1-4）で品質チェック
4. ✅ 改善計画を生成

### 個別エージェント実行

```bash
# 良い点のみ確認
@positive-reviewer このデザインの優れている点を教えてください。

# 改善点のみ確認
@improvement-reviewer このデザインの改善点を教えてください。
```

---

## 🚨 デザインレビュー必須フロー

### Phase 1: Figmaデータ取得

1. **get_design_context** でノード構造を取得
2. **get_screenshot** でビジュアル参照を取得
3. **get_metadata** で全体構造を把握（必要に応じて）

### Phase 2: コードベース分析

4. `resources/css/` のデザイントークン使用状況を確認
5. `components/` の再利用性・保守性を評価
6. `get_errors` で技術的エラーを確認

### Phase 3: 評価と文書化

7. 良い点・改善点を具体的に列挙（必ずエビデンス添付）
8. 優先度付け（必須/高/中/低）
9. 工数見積（XS/S/M/L/XL）

### Phase 4: 改善計画出力

10. `docs/improvement-plan.md` を生成
11. WCAG 2.2 AA監査結果を含める
12. 改善ロードマップ（Quick Win / 短期 / 中期）を明示

---

---

## 📚 レビュー時の参照情報

以下のセクションは、既存デザイン・実装を評価する際の**参照情報**です。
エージェントはこれらを基準に、良い点（トークン使用、一貫性等）と改善点（ハードコード、不統一等）を評価します。

---

## 📐 デザイントークンシステム（評価基準）

このプロジェクトは **Tailwind CSS v4** を使用し、`@theme` ディレクティブでカスタムデザイントークンを定義しています。

**レビュー観点**:

- ✅ **良い実践**: デザイントークンを使用している実装
- ⚠️ **改善対象**: ハードコードされた値（`px`, `#hex`）を使用している実装

### 📁 参照すべきCSSファイル

レビュー時に以下のファイルを確認し、トークン使用状況を評価すること：

- **`resources/css/token.css`** - Spacing, Radius, Shadow, Icon Sizeなどの基本トークン
- **`resources/css/typography.css`** - タイポグラフィ定義（font-family, font-size, line-height, カスタムutilityクラス）
- **`resources/css/color/semantic.css`** - セマンティックカラーシステム（background, object, text, outline, brand, effect）
- **`resources/css/breakpoint.css`** - ブレークポイント定義
- **`resources/css/container.css`** - コンテナ定義
- **`resources/css/app.css`** - 上記の設定をインポートし、Tailwindの基本設定を上書き（**重要：必ず参照**）

### 🔑 Tailwind v4のクラス名ルール（超重要！）

Tailwind v4では、`@theme`で定義したカスタムプロパティを**直接Tailwindクラス名として使用できます**。

**❌ 間違った書き方（使用禁止）:**

```vue
<div class="gap-[--spacing-8]"></div>
<div class="text-[--color-high]"></div>
<div class="bg-[--color-object-white]"></div>
```

**✅ 正しい書き方（必ずこちらを使用）:**

```vue
<div class="gap-8"></div>
<div class="text-high"></div>
<div class="bg-object-white"></div>
```

### トークン→クラス名変換表

| カテゴリ             | CSSカスタムプロパティ     | Tailwindクラス名                      | 使用例                                                                              |
| -------------------- | ------------------------- | ------------------------------------- | ----------------------------------------------------------------------------------- |
| **Spacing**          | `--spacing-8`             | `gap-8`, `p-8`, `m-8`, `px-8`, `py-8` | `gap-8`, `px-16`, `py-24`                                                           |
| **Border Radius**    | `--radius-4`              | `rounded-4`                           | `rounded-4`, `rounded-8`, `rounded-infinity`                                        |
| **Shadow**           | `--shadow-default`        | `shadow-default`                      | `shadow-default`, `shadow-inversion`                                                |
| **Icon Size**        | `--icon-size-16`          | `icon-16`                             | `icon-8`, `icon-16`, `icon-24`                                                      |
| **Text Color**       | `--color-high`            | `text-high`                           | `text-high`, `text-medium`, `text-low`, `text-primary`, `text-danger`, `text-white` |
| **Background Color** | `--color-object-white`    | `bg-object-white`                     | `bg-object-white`, `bg-object-primary`, `bg-background-default`                     |
| **Border Color**     | `--color-outline-divider` | `border-outline-divider`              | `border-outline-divider`, `border-outline-primary`, `border-outline-danger`         |
| **Typography**       | （utility）               | `typography-label-m-normal`           | `typography-title-s`, `typography-heading-l`, `typography-body-m-normal`            |

### 変換の法則

1. **Spacing系**: `--spacing-8` → 数値部分のみ取り出して `gap-8`, `p-8`, `m-8`
2. **Color系**: `--color-object-white` → `--color-`を除いて `bg-object-white`, `text-high`, `border-outline-divider`
3. **Radius系**: `--radius-4` → `--radius-`を除いて `rounded-4`
4. **Shadow系**: `--shadow-default` → `--shadow-`を除いて `shadow-default`
5. **Icon系**: `--icon-size-16` → `--icon-size-`を除いて `icon-16`（token.cssで`@utility icon-*`として定義済み）
6. **Typography**: utilityクラスをそのまま使用 `typography-title-s`, `typography-body-m-normal`

### ⚠️ 注意事項

- **`[--var-name]`の角括弧記法は使わない** - Tailwind v4では直接クラス名として使用できる
- **CSSファイルで`@theme`として定義されているプロパティは、すべて直接クラス名として使える**
- **わからない場合は必ず`resources/css/`内のファイルを確認すること**
- **インラインスタイルは使用しない** - 定義済みのTailwindクラスやカスタムutilityクラスを使用
- **ハードコードされた値（`px`, `#hex`等）を使用しない** - 必ず定義済みトークンを使用

### 実装前の確認事項

- [ ] Figmaから取得したスタイル情報を、上記CSSファイルの定義と照合する
- [ ] 新しいデザイントークンが必要な場合は、既存の命名規則に従って追加提案する
- [ ] クラス名は必ず上記の変換ルールに従うこと
- [ ] プリミティブカラー（`--primitive-*`）やテーマカラー（`--theme-*`）を直接使用せず、セマンティックカラー（`--color-*`）を経由すること

**レビュー時の確認事項**:

- [ ] トークンが適切に使用されているか
- [ ] ハードコードされた値がないか
- [ ] 命名規則に一貫性があるか

---

## �️ 3層カラーシステムアーキテクチャ

このプロジェクトでは、保守性・一貫性・拡張性を実現するため、**3層構造のカラーシステム**を採用しています。

### システム全体図

```
┌────────────────────────────────────────────┐
│          Figma Variables                   │
│   (デザイナーが定義したバリアブル)            │
└───────────────┬────────────────────────────┘
                │
                ▼
┌────────────────────────────────────────────┐
│  Layer 1: Primitive Colors                 │
│  color/_primitive.css                      │
│  • 生の色定義（#ffffff, #42a5f5）           │
│  • --primitive-blue-400: #42a5f5          │
│  • --primitive-gray-900: #212121          │
└───────────────┬────────────────────────────┘
                │
                ▼
┌────────────────────────────────────────────┐
│  Layer 2: Theme Colors                     │
│  color/_theme.css                          │
│  • セマンティックグループ化                  │
│  • --theme-primary-400: var(--primitive-blue-400) │
│  • --theme-neutral-900: var(--primitive-gray-900) │
└───────────────┬────────────────────────────┘
                │
                ▼
┌────────────────────────────────────────────┐
│  Layer 3: Semantic Colors (用途別定義)      │
│  color/semantic.css                        │
│  • @theme inline で Tailwind に注入        │
│  • --color-high: var(--theme-neutral-900) │
│  • --color-object-primary: var(--theme-primary-400) │
│  • --color-outline-divider: var(--theme-neutral-300) │
└────────────────────────────────────────────┘
                │
                ▼
┌────────────────────────────────────────────┐
│       Tailwind CSS v4 Classes              │
│  text-high, bg-object-white                │
│  border-outline-divider                    │
└────────────────────────────────────────────┘
```

### Layer 1: Primitive（基礎色）

**目的**: 色の実体値を1箇所で管理

```css
/* color/_primitive.css */
:root {
  --primitive-blue-400: #42a5f5;
  --primitive-gray-900: #212121;
  --primitive-red-700: #d32f2f;
}
```

- **変更頻度**: 低い（デザインシステム刷新時のみ）
- **責務**: カラーパレットの定義

### Layer 2: Theme（テーマ色）

**目的**: 色を意味のあるグループに分類

```css
/* color/_theme.css */
@import "./_primitive.css";

:root {
  --theme-primary-400: var(--primitive-blue-400);
  --theme-neutral-900: var(--primitive-gray-900);
  --theme-danger-700: var(--primitive-red-700);
}
```

- **変更頻度**: 中程度（テーマ変更時）
- **責務**: 色のカテゴリ化（primary, neutral, danger, success, warning, cta）

### Layer 3: Semantic（用途別色）

**目的**: 実際の使用コンテキストに応じた命名

```css
/* color/semantic.css */
@import "./_theme.css";

@theme inline {
  /* テキスト：高コントラスト */
  --color-high: var(--theme-neutral-900);

  /* オブジェクト：プライマリボタン */
  --color-object-primary: var(--theme-primary-400);

  /* 線：区切り線 */
  --color-outline-divider: var(--theme-neutral-300);
}
```

- **変更頻度**: 高い（UI調整時）
- **責務**: 具体的な使用場所の定義

### ファイル構成とインポート順序

```css
/* app.css - エントリーポイント */
@import "tailwindcss"; /* 1. Tailwind本体 */
@import "tw-animate-css"; /* 2. アニメーション */
@import "./color/semantic.css"; /* 3. カラーシステム（3層すべて含む） */
@import "./token.css"; /* 4. デザイントークン */
@import "./container.css"; /* 5. コンテナ */
@import "./breakpoint.css"; /* 6. ブレークポイント */
@import "./typography.css"; /* 7. タイポグラフィ */
```

**重要**: `semantic.css`は内部で`_theme.css`をインポートし、`_theme.css`は`_primitive.css`をインポートするため、1つのインポートで3層すべてが読み込まれます。

### @theme vs @theme inline

```css
/* token.css: 通常の@theme */
@theme {
  --spacing-8: 8px;
  --radius-4: 4px;
}

/* semantic.css: @theme inline */
@theme inline {
  --color-high: var(--theme-neutral-900);
}
```

- **`@theme`**: 新しいトークンを定義（primitive値から定義）
- **`@theme inline`**: 既存のCSS変数を参照しながら定義（他の層への参照が必要な場合）

### カスタムUtilityクラスの定義

```css
/* token.css - icon-size用のutilityクラス */
@utility icon-* {
  width: --value(--icon-size-*);
  height: --value(--icon-size-*);
}
/* → icon-16, icon-24 などのクラスが自動生成される */

/* typography.css - typography用のutilityクラス */
@utility typography-label-m-normal {
  @apply text-14 font-default leading-100 font-normal;
}
/* → そのまま typography-label-m-normal クラスとして使用可能 */
```

### このシステムの利点

1. **保守性**: Primitive層だけ変更すれば全体に波及
2. **一貫性**: Semantic層で用途を明確化し、開発者が正しい色を選びやすい
3. **拡張性**: 新しい用途を簡単に追加可能
4. **Figma連携**: FigmaのVariable構造と対応しやすい
5. **型安全**: Tailwindクラスとして直接使用できるため、typo防止
6. **テーマ切り替え**: Theme層を変更するだけでダークモード等に対応可能

### 実装時の注意点

- **❌ Primitive層を直接使用しない**: `--primitive-blue-400` を直接参照しない
- **❌ Theme層を直接使用しない**: `--theme-primary-400` を直接参照しない
- **✅ Semantic層のみ使用**: `text-high`, `bg-object-primary` などのクラスを使用
- **✅ 新しい用途が必要な場合**: Semantic層に追加提案する（例：`--color-object-info`）

---

## 🎨 セマンティックカラーシステム（評価基準）

このプロジェクトでは、プリミティブカラー（`--theme-*`）を直接使用せず、セマンティックカラー（`--color-*`）を経由します。

**レビュー観点**:

- ✅ **良い実践**: セマンティックカラー（`text-high`, `bg-object-white`）を使用
- ⚠️ **改善対象**: プリミティブカラーやハードコード値を直接使用

### カテゴリ

- `background-*` - 背景色
- `object-*` - オブジェクト（ボタン、カードなど）の色
- `text-*` / 直接カラー名 - テキスト色（`text-high`, `text-medium`, `text-low`, `text-primary`, `text-danger`）
- `outline-*` - 枠線・境界線の色
- `brand-*` - ブランドカラー（agre, career）
- `effect-*` - エフェクト（影など）

### 使用例

```vue
<!-- 背景 -->
<div class="bg-background-default"></div>
```

---

## 📝 タイポグラフィシステム（評価基準）

Figmaのタイポグラフィ（例：`typography/title/s`）は、対応するutilityクラス（例：`typography-title-s`）を使用します。

**レビュー観点**:

- ✅ **良い実践**: 定義済みのtypographyクラスを使用（`typography-title-s`, `typography-body-m-normal`）
- ⚠️ **改善対象**: インラインスタイルやハードコードされたフォントサイズを使用

### 利用可能なクラス

```vue
<!-- Display -->
<h1 class="typography-display-m">ディスプレイ（中）</h1>
<h2 class="typography-display-s">ディスプレイ（小）</h2>

<!-- Title -->
<h2 class="typography-title-l">タイトル（大）</h2>
<h3 class="typography-title-m">タイトル（中）</h3>
<h4 class="typography-title-s">タイトル（小）</h4>

<!-- Heading -->
<h5 class="typography-heading-l">見出し（大）</h5>
<h6 class="typography-heading-m">見出し（中）</h6>

<!-- Body -->
<p class="typography-body-l-normal">本文（大・通常）</p>
<p class="typography-body-l-bold">本文（大・太字）</p>
<p class="typography-body-m-normal">本文（中・通常）</p>
<p class="typography-body-m-bold">本文（中・太字）</p>
<p class="typography-body-s-normal">本文（小・通常）</p>
<p class="typography-body-s-bold">本文（小・太字）</p>

<!-- Label -->
<span class="typography-label-l-normal">ラベル（大・通常）</span>
<span class="typography-label-l-bold">ラベル（大・太字）</span>
<span class="typography-label-m-normal">ラベル（中・通常）</span>
<span class="typography-label-m-bold">ラベル（中・太字）</span>
<span class="typography-label-s-normal">ラベル（小・通常）</span>
<span class="typography-label-s-bold">ラベル（小・太字）</span>
<span class="typography-label-xs-normal">ラベル（極小・通常）</span>
<span class="typography-label-xs-bold">ラベル（極小・太字）</span>
```

---

## 🏗️ コンポーネント構造（評価基準）

**レビュー観点**:

- ✅ **良い実践**: 適切なディレクトリ配置、コンポーネントの再利用性が高い
- ⚠️ **改善対象**: 重複コンポーネント、命名規則の不統一

### ディレクトリ構成

```
resources/js/
├── components/           # 共通コンポーネント（Agre-ARMS用）
│   ├── domain/          # ドメイン固有コンポーネント
│   └── ui/              # 汎用UIコンポーネント
├── recruit-site/        # リクルートサイト専用
│   ├── components/
│   │   ├── domain/     # リクルートサイト固有コンポーネント
│   │   └── ui/         # リクルートサイトUIコンポーネント
│   └── layouts/        # レイアウトコンポーネント
└── pages/               # ページコンポーネント（Inertia.js）
    ├── agre-arms/      # Agre-ARMSページ
    └── recruit-site/   # リクルートサイトページ
```

### 命名規則

- **コンポーネント**: パスカルケース（`UserCard.vue`, `JobMasterForm.vue`）
- **composables**: キャメルケース + `use` prefix（`useAuth.ts`, `useFormValidation.ts`）
- **型定義**: パスカルケース + `Type` suffix（`UserType`, `JobMasterDataType`）

---

## ⚙️ フレームワーク & ライブラリ

- **フロントエンド**: Vue 3（Composition API）+ TypeScript
- **ルーティング**: Inertia.js v2（SPA的なUXをサーバーサイドルーティングで実現）
- **スタイリング**: Tailwind CSS v4（`@theme`によるカスタムトークン）
- **アイコン**: Font Awesome（既存のアイコンを優先使用）
- **状態管理**: Composition API（`ref`, `computed`, `reactive`）+ VueUse
- **フォーム処理**: Inertia.js `useForm()` または `<Form>` component

**レビュー観点**:

- ✅ **良い実践**: 適切なフレームワーク使用、型定義の完備
- ⚠️ **改善対象**: 型定義の欠如、非推奨APIの使用

---

## ♿ アクセシビリティ（評価基準）

**レビュー観点**:

- ✅ **良い実践**: セマンティックHTML、適切なaria属性、WCAG 2.2 AA準拠
- ⚠️ **改善対象**: カラーコントラスト不足、キーボード操作不可、代替テキスト欠如

**チェック項目**:

- **セマンティックHTML**: 適切なタグを使用（`<button>`, `<nav>`, `<article>`等）
- **aria属性**: 必要に応じて追加（`aria-label`, `aria-describedby`等）
- **キーボード操作**: `tabindex`, `@keydown`等でキーボード操作を確保
- **カラーコントラスト**: WCAG 2.2 AA基準を満たす

---

## 📱 レスポンシブ設計（評価基準）

ブレークポイントは `resources/css/breakpoint.css` で定義されています。

**レビュー観点**:

- ✅ **良い実践**: モバイルファースト、適切なブレークポイント使用
- ⚠️ **改善対象**: 固定幅、ブレークポイント未対応

**使用例**:

```vue
<!-- モバイルファースト -->
<div class="px-16 py-24">
    <!-- 640px以上 -->
    <div class="sm:px-24 sm:py-32">
        <!-- 768px以上 -->
        <div class="md:px-32 md:py-48">
            <!-- 1024px以上 -->
            <div class="lg:px-48 lg:py-64">
                コンテンツ
            </div>
        </div>
    </div>
</div>
```

---

## 🎨 スタイリングルール（評価基準）

**レビュー観点**:

- ✅ **良い実践**: Tailwindクラス使用、トークン活用、一貫性のあるスタイリング
- ⚠️ **改善対象**: インラインスタイル、ハードコード値、不統一なスタイリング

**評価基準**:

1. **Tailwind utility classesを使用** - インラインスタイルは使用しない
2. **定義済みトークンを必ず使用** - ハードコードされた値（`px`, `#hex`等）を使用しない
3. **`resources/css/`内のファイルを参照** - 新しいトークンが必要な場合は、既存の命名規則に従って提案する
4. **レスポンシブデザイン** - `sm:`, `md:`, `lg:` などのブレークポイントを活用
5. **ダークモード対応** - 既存ページがダークモードをサポートしている場合は、新規ページも `dark:` を使用
