# Changelog

## 1.1.0 (2026-07-19)

### 修正

- **2025年版（令和7年度）の発効日を厚生労働省の公式データに修正**
  - 従来はほぼ全県 2025-10-01 としていたが、実際の発効日は都道府県ごとに
    2025-10-01（栃木）〜 2026-03-31（秋田）に分散している
  - 出典: [厚生労働省 地域別最低賃金の全国一覧](https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/koyou_roudou/roudoukijun/minimumichiran/)
- 最初の年版の発効日前（前年版が存在しない日付）を指定した場合、
  未発効の額を返さず `DatasetNotFoundForDate` エラーを返すよう修正
- `DatasetNotFoundForDate` の `next` 提案が、年版全体の開始日ではなく
  当該都道府県の発効日を返すよう改善

### 追加

- `PrefCode` 型エイリアスを公開
- LICENSE ファイル・CI（GitHub Actions）・API ドキュメントを追加

## 1.0.1

- 2024年版・2025年版データセットを同梱した初期リリース
