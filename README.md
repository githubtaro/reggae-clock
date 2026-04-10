# 🎵 Reggae Clock

レゲエ・DJ スタイルのウェブ時計アプリ。GitHub Pages で動作する単一 HTML ファイルです。

![License](https://img.shields.io/badge/license-MIT-green)
![Deploy](https://img.shields.io/badge/deploy-GitHub%20Pages-yellow)

---

## 機能

- **アナログ時計** — ラスタカラーの目盛り・秒針のなめらか回転（ミリ秒補間）
- **デジタル時刻** — HH:MM:SS 表示（Orbitron フォント）
- **日付・曜日** — YYYY年MM月DD日（曜日）表示
- **フルスクリーン** — `F` キーまたは右下ボタンで切替

---

## デモ

> GitHub Pages URL をここに記載してください  
> 例: `https://your-username.github.io/reggae-clock/`

---

## 使い方

### ローカルで確認

```bash
# index.html をブラウザで直接開くだけ
open index.html        # macOS
start index.html       # Windows
```

### GitHub Pages にデプロイ

```bash
git add index.html
git commit -m "add reggae clock"
git push

# リポジトリの Settings → Pages → Branch: main / (root) → Save
```

---

## ファイル構成

```
/
├── index.html      # アプリ本体（全コード含む単一ファイル）
└── README.md
```

外部依存は Google Fonts（Orbitron / Bebas Neue）のみ。

---

## デザイン

| 要素 | 詳細 |
|------|------|
| カラー | ラスタファリカラー（赤 / 黄 / 緑）+ ほぼ黒の背景 |
| フォント | Orbitron（時刻）、Bebas Neue（日付） |
| 外周リング | 3色 conic-gradient + hue-rotate アニメーション |

---

## ライセンス

MIT
