# ショッピングモール テナント分析システム - 開発ドキュメント

## プロジェクト概要
架空のショッピングモール向けテナント管理ダッシュボードのデモサイト。
58店舗のデータを可視化し、売上・坪効率・ジャンル別のフィルタリングとヒートマップ表示機能を提供。

## 公開URL
- GitHub Pages: https://lean-nishikata.github.io/public-floormap-demo/
- リポジトリ: git@github.com:lean-nishikata/public-floormap-demo.git

## ファイル構成
```
/
├── index.html          # メインのダッシュボード（ビジネス版）
├── svg/
│   └── image.svg      # フロアマップSVG（58区画）
└── README.md          # このドキュメント
```

## 主要機能

### 1. フィルタリング機能
- **ジャンルフィルター**（複数選択可）
  - ファッション（#E9EFB4）
  - グッズ（#C6E1F5）
  - レストラン・フード（#FCDD8F）
  - サービス（#EBD8E9）

- **売上レンジスライダー**
  - 範囲：¥0 - ¥3,600,000,000
  - ジャンル選択に応じて動的に範囲が変化

- **坪効率レンジスライダー**
  - 範囲：¥0/坪 - ¥116,000,000/坪
  - ジャンル選択に応じて動的に範囲が変化

### 2. 表示モード
- **通常表示**: ジャンル別色分け
- **売上ヒートマップ**: 赤のグラデーション
- **坪効率ヒートマップ**: 緑のグラデーション

### 3. インタラクション
- **マウスオーバー**: 店舗詳細を右パネルに表示
- **クリック**: 詳細パネルを下部に展開
- **SVGホバー**: 1.15倍に拡大、最前面表示
- **スライダー**: トラック/プログレスバークリックでハンドル移動

## 技術仕様

### カラーパレット
```javascript
const genreColors = {
  fashion: '#E9EFB4',    // 薄黄緑
  lifestyle: '#C6E1F5',  // 薄青（グッズ）
  food: '#FCDD8F',       // 薄オレンジ
  service: '#EBD8E9'     // 薄紫
};
```

### スライダー動的範囲調整
```javascript
// ジャンル選択時に最大値を再計算
maxSales = Math.ceil((maxSales * 1.2) / 100000000) * 100000000;
maxEfficiency = Math.ceil((maxEfficiency * 1.2) / 1000000) * 1000000;
```

### SVGエリアID規則
- 形式: `area-01` から `area-58`
- 2桁ゼロパディング必須

## 重要な実装詳細

### 1. SVG処理
- SVGは`<object>`タグで読み込み
- 各エリアの`fill`属性を動的に変更
- `transform-origin: center; transform-box: fill-box;`でホバー拡大

### 2. z-index問題の解決
```javascript
function bringToFront(element) {
  element.parentNode.appendChild(element);
}
```

### 3. スライダーのクリック領域拡大
```css
.range-track {
  padding: 8px 0;
  margin-top: -8px;
}
```

### 4. 店舗データ構造
```javascript
shopData = {
  1: { 
    name: "ファッションA",
    genre: "fashion",
    sales: 2540940563,
    area: 45,
    efficiency: 56465346,
    change: 12.5  // 前月比%
  },
  // ... 58店舗分
}
```

## 注意事項

### プライバシー配慮
- すべての店舗名を匿名化（元ネタが分からないように）
- ヘッダーに「※このデータは全て架空のものです」表示
- 実在の企業名・ブランド名は使用しない

### パフォーマンス
- 売上データは実際の100倍スケール（億単位）
- 数値は`toLocaleString()`でカンマ区切り表示
- ヒートマップは選択ジャンル内で正規化

### ブラウザ対応
- モダンブラウザ（Chrome, Firefox, Safari, Edge）
- SVG対応必須
- CSS Grid/Flexbox使用

## ローカル開発

### サーバー起動
```bash
python3 -m http.server 8000
# http://localhost:8000 でアクセス
```

### Git操作
```bash
# 変更をコミット
git add .
git commit -m "コミットメッセージ"
git push origin main

# GitHub Pages更新（数分待つ）
```

## 今後の拡張案
- [ ] 2F、3F、全体表示（現在は1Fのみ）
- [ ] 実際の売上推移グラフ
- [ ] CSVエクスポート機能
- [ ] 店舗検索機能
- [ ] レスポンシブ対応強化

## トラブルシューティング

### GitHub Pagesが更新されない
1. キャッシュクリア（Cmd+Shift+R）
2. シークレットモードで確認
3. URLに`?v=数字`を追加
4. 10分程度待つ

### SVGが表示されない
- `svg/image.svg`のパスを確認
- `<object>`タグのロードイベントを確認
- コンソールでエラーチェック

### スライダーが動かない
- min/max属性の値を確認
- `updateSliderConfig`関数のデバッグ
- フィルター適用後の範囲再計算を確認

## 連絡先
このプロジェクトはデモ用です。
実装に関する質問は開発時のログを参照してください。

---
最終更新: 2025年9月8日