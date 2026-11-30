# M0-03: Python / Geant4 共通データ形式（v1）

- 策定日: 2026-11-30
- 対応タスク: [M0-03 / Issue #3](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/3)
- 状態: 設計完了・`main` 反映済み（本実装・数値実験は未実施）
- 正本: [docs/data_format.md (main)](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/main/docs/data_format.md)
- 反映済み PR: [PR #9](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/9)（マージ時点の版: [956b7bc](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/956b7bc00b87071a052dee0901e4ad62f038a6c3/docs/data_format.md)）
- 判断記録: [ADR-0003](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0003-Common-Data-Format)
- 選別・評価仕様: [M0-02 設計書（main）](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/main/docs/python_coincidence_model.md)
- 手製サンプル: [docs/examples/common_data_v1/](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/main/docs/examples/common_data_v1/README.md)

本ページは共通データ契約 v1.0.0 の要約と正本リンクを掲載する。
詳細な列定義、制約、変換手順、検証項目は `main` の正本を参照する。

## 契約の要点

- **観測と選別の境界（§2–3）**: `observations.csv`・`hits.csv`・`candidates.csv`・`selections/<selection_id>/pairs.csv` で観測量と選別結果を表し、選別器へ真値ラベルを渡さない。
- **評価専用の真値（§4）**: `events.csv` に未検出・区間外を含む全生成イベントを残し、`hit_truth.csv` に複数由来の寄与を保持する。
- **Geant4 変換と背景合流（§5）**: `geant4_events.csv`・`geant4_deposits.csv` から絶対時刻配置・共通クロック固定幅ビン集約・合成背景の観測ヒット合流を行う。
- **再現性と保存構造（§6–7）**: `metadata.json` にスキーマ版・パラメータ・乱数系列・コード版・入力 SHA-256 を記録し、生データは `data/raw/`（Git 管理外）、集計（`summary.json`・`histograms.csv`）とメタデータ写しは `data/results/` に保存する。
- **手製サンプル（§9）**: `docs/examples/common_data_v1/` に 20 µs 区間の変換・欠測・候補化・ペアリング・集計の例（シミュレーション結果ではない）を収録し、チェックサムと変換・集計の一致を確認済み。

## 後続タスク

M1-02 / M1-05 で型・入力検証・決定的テスト、M2 で結果保存と集計、M4 で Geant4 出力と変換器（ビン幅の検証を含む）を実装する。
