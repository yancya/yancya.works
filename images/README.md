# 画像ディレクトリ

このディレクトリには、サイトで使用する画像ファイルを配置します。

**詳細な画像仕様:** `IMAGE_SPEC.md` を参照してください。

## 現在のファイル

### 使用中
- `logo.webp` - ヘッダーロゴ（表示用）
- `logo.png` - ロゴの元データ
- `hero-yancya.webp` - ヒーロー背景画像（現状 OGP 画像にも流用中）
- `hero-yancya.png` - ヒーロー画像の元データ
- `favicon.ico` - ファビコン (16x16, 32x32)
- `favicon.svg` - SVGファビコン
- `favicon-16x16.png` / `favicon-32x32.png` - ファビコン
- `favicon-192x192.png` - ファビコン 192x192 (Android用)
- `favicon-512x512.png` - ファビコン 512x512 (PWA用)

### 未使用（プレースホルダー、issue #5 で正式画像に置き換え予定）
- `ogp-placeholder.jpg` - OGP画像プレースホルダー (1200x630px)

## 追加予定ファイル（open issue で管理中）

### OGP画像（#5）
現状 `og:image` はヒーロー画像を流用しているため、正式な 1200x630px の OGP 画像を作成予定。

### ポートフォリオ画像（#6, #10, #11）
実績セクション4項目のうち2項目が画像プレースホルダーのまま。仕様は `IMAGE_SPEC.md` の「5. 実績・ポートフォリオ画像」節を参照:
- サイズ: 800x600(4:3) または 1200x800
- フォーマット: WebP 推奨
- 容量: 各200KB以下

## 画像最適化

画像を追加する際は、以下のツールで最適化することを推奨：
- TinyPNG (https://tinypng.com/)
- Squoosh (https://squoosh.app/)
- ImageOptim (Mac用アプリ)
- cwebp コマンドラインツール（WebP変換）
