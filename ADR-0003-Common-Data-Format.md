# ADR-0003: Python と Geant4 の共通データ契約

- 日付: 2026-11-30
- ステータス: Proposed
- 対応タスク: [M0-03 / Issue #3](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/3)
- 正本: [docs/adr/0003-common-data-format.md (main)](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/8c139134ee6a9f28645152e2f83ac83f49f330dc/docs/adr/0003-common-data-format.md)
- 反映済み PR: [PR #9](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/9)（マージ時点の版: [956b7bc](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/956b7bc00b87071a052dee0901e4ad62f038a6c3/docs/adr/0003-common-data-format.md)）
- 関連する設計: [M0-03 のデータ契約](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-03-Common-Data-Format)

## 決定の要点

- 入出力には UTF-8 の CSV と JSON を用い、スキーマ版（v1.0.0）を実行単位で記録する。
- 観測ヒットは不透明な非負整数 ID と 4 項目（`hit_id`, `time_us`, `detector_id`, `energy_mev`）で構成し、由来・エネルギー非依存の割当て規則を固定する。
- 生成イベント台帳（`events.csv`）とヒット由来対応表（`hit_truth.csv`）を分離し、複数由来の集約ヒットと未検出イベントを評価専用に保持する。
- Geant4 のイベント内相対時刻へ発生時刻を加え、固定幅の共通時間ビンで付与エネルギーを集約する（末尾部分ビンは区間終端で切り、幅の補正を行わない）。
- 大量の生データは `data/raw/`（Git 管理外）、集計と実行条件は `data/results/`、手製の契約例は `docs/examples/common_data_v1/` に配置する。

Python 内の型・選別・評価は M1 と M2-01 で実装済み。
CSV/JSON の永続化と往復検証は [M2-02: 汎用 CLI と共通データ入出力](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-02-Simulation-IO) で実装・検証済み（[PR #24](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/24)（レビュー対応済み・再確認待ち、[598c122](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/598c122213fa98880d2f2e0b095e9f7c9d8806c5)））。

作業計画、代替案、トレードオフの詳細は `main` の正本を参照する。
