# Agent Skills

[English](README.md) | [한국어](README.ko.md) | [中文](README.zh.md) | **日本語**

---

AIコーディングエージェント向けのスキルコレクションです。スキルはエージェントの機能を拡張するパッケージ化された指示とスクリプトです。

スキルは[Agent Skills](https://agentskills.io/)フォーマットに準拠しています。

> **注意：** このリポジトリは[vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)からforkし、React.js専用プロジェクト向けにカスタマイズしています。

## オリジナルからの変更点

このforkはreact-best-practicesスキルからNext.js関連のコンテンツを削除しました。Next.jsを使用せずReact.jsのみを使用するチームの場合、フレームワークパターンが混在しているとAIエージェントが一貫性のないコードを生成する可能性があります。

| オリジナルパターン | 変換後 |
|------------------|-------|
| `next/dynamic` | `React.lazy()` + `Suspense` |
| Next.js `optimizePackageImports` | Viteプラグイン (`vite-plugin-optimize-barrel-imports`) |
| Next.js `after()` API | `on-finished`パッケージ / Expressイベントパターン |

**LLMにとってのメリット：**
- 無関係なフレームワークパターンのないクリーンなコンテキスト
- より一貫したコード生成
- 「Next.jsを使用しないでください」などの条件付き指示が不要

## 利用可能なスキル

### react-best-practices

Vercelエンジニアリングチームによる React パフォーマンス最適化ガイドラインです。8つのカテゴリにわたる40以上のルールが、影響度に基づいて優先順位付けされています。

**使用するタイミング：**
- 新しいReactコンポーネントを作成する時
- データフェッチング（クライアントまたはサーバーサイド）を実装する時
- パフォーマンス問題のコードレビュー時
- バンドルサイズまたはロード時間を最適化する時

**対象カテゴリ：**
- ウォーターフォールの排除（Critical）
- バンドルサイズ最適化（Critical）
- サーバーサイドパフォーマンス（High）
- クライアントサイドデータフェッチング（Medium-High）
- 再レンダリング最適化（Medium）
- レンダリングパフォーマンス（Medium）
- JavaScriptマイクロ最適化（Low-Medium）

### web-design-guidelines

Webインターフェースのベストプラクティス準拠をUIコードでレビューします。アクセシビリティ、パフォーマンス、UXを網羅する100以上のルールでコードを監査します。

**使用するタイミング：**
- 「UIをレビューして」
- 「アクセシビリティをチェックして」
- 「デザインを監査して」
- 「UXをレビューして」
- 「ベストプラクティスに沿っているかサイトをチェックして」

**対象カテゴリ：**
- アクセシビリティ（aria-labels、セマンティックHTML、キーボードハンドラ）
- フォーカス状態（可視フォーカス、focus-visibleパターン）
- フォーム（オートコンプリート、バリデーション、エラーハンドリング）
- アニメーション（prefers-reduced-motion、compositor対応トランスフォーム）
- タイポグラフィ（スマートクォート、省略記号、tabular-nums）
- 画像（サイズ指定、遅延読み込み、altテキスト）
- パフォーマンス（仮想化、レイアウトスラッシング、preconnect）
- ナビゲーションと状態（URLが状態を反映、ディープリンク）
- ダークモードとテーマ（color-scheme、theme-color meta）
- タッチとインタラクション（touch-action、tap-highlight）
- ロケールとi18n（Intl.DateTimeFormat、Intl.NumberFormat）

### vercel-deploy-claimable

アプリケーションとウェブサイトをVercelに即座にデプロイします。claude.aiとClaude Desktopで会話から直接デプロイできるよう設計されています。デプロイは「クレーム可能」- ユーザーは自分のVercelアカウントに所有権を移転できます。

**使用するタイミング：**
- 「アプリをデプロイして」
- 「本番にデプロイして」
- 「ライブにプッシュして」
- 「デプロイしてリンクをちょうだい」

**機能：**
- `package.json`から40以上のフレームワークを自動検出
- プレビューURL（ライブサイト）とクレームURL（所有権移転）を返却
- 静的HTMLプロジェクトを自動処理
- アップロードから`node_modules`と`.git`を除外

**仕組み：**
1. プロジェクトをtarballにパッケージング
2. フレームワークを検出（Vite、Astroなど）
3. デプロイサービスにアップロード
4. プレビューURLとクレームURLを返却

**出力：**
```
デプロイ成功！

Preview URL: https://skill-deploy-abc123.vercel.app
Claim URL:   https://vercel.com/claim-deployment?code=...
```

## インストール

```bash
npx add-skill ddaakk/agent-skills
```

## 使い方

インストール後、スキルは自動的に利用可能になります。エージェントが関連タスクを検出すると、そのスキルを使用します。

**例：**
```
アプリをデプロイして
```
```
このReactコンポーネントのパフォーマンス問題をレビューして
```

## スキル構造

各スキルには以下が含まれます：
- `SKILL.md` - エージェント向け指示
- `scripts/` - 自動化用ヘルパースクリプト（オプション）
- `references/` - サポートドキュメント（オプション）

## ライセンス

MIT
