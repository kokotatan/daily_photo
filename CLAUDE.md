# Obsidian Photo Diary — CLAUDE.md

## プロジェクト概要

写真を撮る（アップロードする）だけで、その日のニュース・位置情報・気象情報が自動で付与され、Obsidian Vault に日記 Markdown が蓄積されていく Web アプリ。

**コンセプト**: 「撮るだけ日記」— 写真 1 枚が 1 日のコンテキストを丸ごとキャプチャする。

## 技術スタック

| レイヤー | 技術 |
|----------|------|
| フレームワーク | Next.js 14+ (App Router) |
| 言語 | TypeScript (strict mode) |
| スタイリング | Tailwind CSS |
| 画像処理 | exifr (EXIF 抽出) |
| API — 気象 | OpenWeatherMap API |
| API — ニュース | NewsAPI.org (or GNews) |
| API — 逆ジオコーディング | Nominatim (OpenStreetMap) |
| Vault 保存 | GitHub API (Octokit) |
| 認証 | GitHub OAuth (Vault リポへのアクセス) |
| デプロイ | Cloudflare Workers(未設定。個人開発の既定) |

## アーキテクチャ

```
[スマホ/PC ブラウザ]
        │
        ▼
[Next.js App] ── フロント: 写真アップロード UI (モバイルファースト)
        │
        ▼
[API Route: /api/diary]
   ├── 1. EXIF 抽出 (日時, GPS座標)
   │      ※ EXIF なければ → ブラウザ Geolocation + 現在時刻
   ├── 2. 逆ジオコーディング (座標 → 地名)
   ├── 3. 気象 API 呼び出し
   ├── 4. ニュース API 呼び出し
   ├── 5. Markdown 生成
   └── 6. GitHub API で Vault リポに push
              │
              ▼
       [GitHub Repo: obsidian-vault]
              │
              ▼
       [Obsidian — PC/スマホで pull して閲覧]
```

## Markdown テンプレート (生成される日記)

```markdown
---
date: {{YYYY-MM-DD}}
time: {{HH:mm}}
location: {{地名}}
coordinates: [{{lat}}, {{lon}}]
weather: {{天気}}
temperature: {{気温}}°C
tags: [diary, photo]
---

# {{YYYY年MM月DD日}} ({{曜日}})

## 📸 今日の一枚
![[photos/{{filename}}]]

## 📍 場所
{{地名}} ({{都道府県}}, {{国}})

## 🌤 天気
{{天気}} / {{気温}}°C / 湿度 {{humidity}}%

## 📰 今日のニュース
{{#each news}}
- **{{title}}** — {{source}}
{{/each}}

## ✍️ メモ
{{user_memo}}
```

## ディレクトリ構成

```
obsidian-photo-diary/
├── CLAUDE.md                 # ← このファイル
├── package.json
├── next.config.ts
├── tsconfig.json
├── tailwind.config.ts
├── .env.local.example        # API キーのテンプレート
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx          # メイン UI (写真アップロード)
│   │   ├── api/
│   │   │   ├── diary/
│   │   │   │   └── route.ts  # メイン処理エンドポイント
│   │   │   ├── auth/
│   │   │   │   └── github/
│   │   │   │       └── route.ts
│   │   │   └── health/
│   │   │       └── route.ts
│   │   └── history/
│   │       └── page.tsx      # 過去日記一覧 (optional)
│   ├── components/
│   │   ├── PhotoUploader.tsx
│   │   ├── DiaryPreview.tsx
│   │   ├── MemoInput.tsx
│   │   └── StatusFeedback.tsx
│   ├── lib/
│   │   ├── exif.ts           # EXIF 抽出ユーティリティ
│   │   ├── weather.ts        # OpenWeatherMap クライアント
│   │   ├── news.ts           # ニュース API クライアント
│   │   ├── geocode.ts        # 逆ジオコーディング
│   │   ├── markdown.ts       # Markdown テンプレートエンジン
│   │   ├── github.ts         # GitHub API (Octokit) ラッパー
│   │   └── image.ts          # 画像リサイズ・最適化
│   └── types/
│       └── index.ts          # 共通型定義
└── public/
    └── icons/                # PWA アイコン等
```

## 環境変数 (.env.local)

```
# GitHub OAuth
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GITHUB_VAULT_REPO=username/obsidian-vault   # 対象リポ
GITHUB_VAULT_BRANCH=main

# API Keys
OPENWEATHERMAP_API_KEY=
NEWS_API_KEY=

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## 実装の優先順位

### Phase 1: MVP (まずこれだけで動く)
1. 写真アップロード UI (カメラ撮影 or ギャラリー選択)
2. EXIF から日時・GPS 抽出
3. 逆ジオコーディング
4. 気象データ取得
5. ニュース取得
6. Markdown 生成 → プレビュー表示
7. GitHub API で push

### Phase 2: 体験改善
8. メモ入力欄
9. GitHub OAuth 認証フロー
10. PWA 化 (ホーム画面追加、オフライン対応)
11. 過去日記一覧・検索

### Phase 3: 拡張
12. AI 要約 (Claude API で 1 日のコンテキストをサマライズ)
13. タグ自動付与
14. 複数写真対応
15. Obsidian Graph View 用のリンク自動生成

## コーディング規約

- TypeScript strict mode、any 禁止
- コンポーネントは関数コンポーネント + hooks
- API Route 内のエラーは try-catch で包み、構造化レスポンスを返す
- コミットメッセージ: conventional commits (feat:, fix:, docs:, refactor:)
- 日本語コメント OK、変数名は英語
- レスポンシブデザイン: モバイルファースト (min-width ブレイクポイント)

## 注意事項

- EXIF が無い写真が多い（スクショ、SNS保存画像等）→ フォールバックとしてブラウザ Geolocation API + 現在時刻を使う
- GitHub API のレートリミット: 認証済みで 5,000 req/h → 個人利用なら十分
- 画像は Base64 で GitHub に push するか、別途 R2/S3 にアップして URL を埋め込むか → MVP は Base64 で GitHub 直 push
- NewsAPI の無料枠: 100 req/day → 個人日記なら十分
- Nominatim は利用規約で 1 req/sec 制限 → 遵守する
