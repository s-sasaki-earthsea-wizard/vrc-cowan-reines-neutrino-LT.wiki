# M0-03: Python / Geant4 共通データ形式（v1）

- 策定日: 2026-11-30
- 対応タスク: [M0-03 / Issue #3](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/3)
- 状態: 設計完了・main 反映済み（Python の型・選別・評価は実装済み、正式試行専用の保存は [PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（マージ済み、[947d4a4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/947d4a41afe642e5a7222cff7f27ad4f9564d8a2)））
- 正本: [docs/data_format.md (main)](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/e618bbfefbba8df5cc33d61c0ffe776a6af98592/docs/data_format.md)
- 反映済み PR: [PR #9](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/9)（マージ時点の版: [956b7bc](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/956b7bc00b87071a052dee0901e4ad62f038a6c3/docs/data_format.md)）
- 判断記録: [ADR-0003](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0003-Common-Data-Format)
- 選別・評価仕様: [M0-02 設計書（main）](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/python_coincidence_model.md)
- 手製サンプル: [docs/examples/common_data_v1/](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/examples/common_data_v1/README.md)

本ページは共通データ契約 v1.0.0 の要約と正本リンクを掲載する。
詳細な列定義、制約、変換手順、検証項目は `main` の正本を参照する。

## 契約の要点

- **観測と選別の境界（§2–3）**: `observations.csv`・`hits.csv`・`candidates.csv`・`selections/<selection_id>/pairs.csv` で観測量と選別結果を表し、選別器へ真値ラベルを渡さない。
- **評価専用の真値（§4）**: `events.csv` に未検出・区間外を含む全生成イベントを残し、`hit_truth.csv` に複数由来の寄与を保持する。
- **Geant4 変換と背景合流（§5）**: `geant4_events.csv`・`geant4_deposits.csv` から絶対時刻配置・共通クロック固定幅ビン集約・合成背景の観測ヒット合流を行う。
- **再現性と保存構造（§6–7）**: `metadata.json` にスキーマ版・パラメータ・乱数系列・コード版・入力 SHA-256 を記録し、生データは `data/raw/`（Git 管理外）、集計（`summary.json`・`histograms.csv`）とメタデータ写しは `data/results/` に保存する。
- **手製サンプル（§9）**: `docs/examples/common_data_v1/` に 20 µs 区間の変換・欠測・候補化・ペアリング・集計の例（シミュレーション結果ではない）を収録し、チェックサムと変換・集計の一致を確認済み。

## 後続タスク

M1 で型・入力検証・選別・決定的テスト、[M2-01](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-01-Truth-Evaluation) で評価集計を実装・検証した。
[M2-03](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-03-Formal-Numerical-Experiments) では正式試行専用ドライバで v1 形式の観測・真値・選別結果・メタデータと集計を保存した（[PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（マージ済み、[947d4a4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/947d4a41afe642e5a7222cff7f27ad4f9564d8a2)））。
[M2-02: 汎用 CLI と共通データ入出力](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-02-Simulation-IO) は汎用 CLI と CSV/JSON 往復・metadata・保存結果の参照整合性を実装・検証済み（[PR #24](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/24)（マージ済み、[e618bbf](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/e618bbfefbba8df5cc33d61c0ffe776a6af98592)））。
[共通データ契約](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/e618bbfefbba8df5cc33d61c0ffe776a6af98592/docs/data_format.md) と [実装・検証記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/e618bbfefbba8df5cc33d61c0ffe776a6af98592/docs/m2_02_simulation_io.md) を参照。
汎用 CLI は main にマージ済み。
Geant4 の出力・変換器（ビン幅の検証を含む）は M4 の範囲。
