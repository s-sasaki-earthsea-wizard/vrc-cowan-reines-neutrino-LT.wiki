# M1-05: 選別の決定的テストと生成器との結合

- 状態: レビュー済み・マージ済み（[PR #16](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/16)、[Issue #15](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/15)）
- 正本: [検証記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/76480ba891efe2b573ae1ab77494528e9eb683d3/docs/m1_05_selection_tests.md)

先行テスト 77 件の期待値を維持し、追加単体29件・結合7件を含む全253件がマージ時に合格した。
10 変種の検出と独立参照実装、seed 42 の E02〜E04 計画規模生成・6 窓スモークを検証した。
この M1 スモークの受理数は当時の真偽未評価の観測計数。
真偽評価は [M2-01](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-01-Truth-Evaluation) で実装済み。
[M2-03 の正式試行](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-03-Formal-Numerical-Experiments) は [PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（マージ済み、[947d4a4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/947d4a41afe642e5a7222cff7f27ad4f9564d8a2)）。
汎用データ入出力は [M2-02: 汎用 CLI と共通データ入出力](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-02-Simulation-IO) で実装・検証済み（[PR #24](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/24)（レビュー対応済み・再確認待ち、[598c122](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/598c122213fa98880d2f2e0b095e9f7c9d8806c5)））。
