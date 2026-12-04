# M2-01: 真偽分類と評価集計

- 状態: 実装・レビュー・マージ済み（[PR #21](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/21)、[Issue #19](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/19)）。
- 正本: [評価 API と検証記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/8c139134ee6a9f28645152e2f83ac83f49f330dc/docs/m2_01_evaluation.md)。

観測のみの選別結果に対し真値を事後照合し、真偽分類・欠測、指標の分子と分母、全適格対、競合、5種の遅延分布を集計する。
適用外の真値依存項目は null とし、観測計数を保持する。
マージ後の標準 make test は363件合格。
独立参照・変種検証、小規模結合と seed 42・1窓の計画規模スモークを確認した。
評価器を変更せずに [M2-03 の正式統計試行](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-03-Formal-Numerical-Experiments) と [M2-04 の発表図](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-04-Presentation-Figures) を作成した（[PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（[269382d](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/269382d3f1fd99b41f66571806d01508aaeec3d1)、レビュー中・未マージ））。
汎用 CLI と CSV/JSON 読み戻しは M2-02 の残作業。
次の課題は [成果・ロードマップ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/Project-Status-and-Roadmap) を参照。
