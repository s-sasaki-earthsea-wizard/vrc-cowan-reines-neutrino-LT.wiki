# M2-01: 真偽分類と評価集計

- 状態: 実装・レビュー・マージ済み（[PR #21](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/21)、[Issue #19](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/19)）。
- 正本: [評価 API と検証記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m2_01_evaluation.md)。

観測のみの選別結果に対し真値を事後照合し、真偽分類・欠測、指標の分子と分母、全適格対、競合、5種の遅延分布を集計する。
適用外の真値依存項目は null とし、観測計数を保持する。
マージ後の標準 make test は363件合格。
独立参照・変種検証、小規模結合と seed 42・1窓の計画規模スモークを確認した。
評価器を変更せずに [M2-03 の正式統計試行](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-03-Formal-Numerical-Experiments) と [M2-04 の発表図](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-04-Presentation-Figures) を作成した（[PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（マージ済み、[947d4a4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/947d4a41afe642e5a7222cff7f27ad4f9564d8a2)））。
評価器を再利用した [M2-02: 汎用 CLI と共通データ入出力](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-02-Simulation-IO) は実装・検証済み（[PR #24](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/24)（レビュー対応済み・再確認待ち、[598c122](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/598c122213fa98880d2f2e0b095e9f7c9d8806c5)））。
次の課題は [成果・ロードマップ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/Project-Status-and-Roadmap) を参照。
