# M2-01: 真偽分類と評価集計

- 状態: 実装・レビュー・マージ済み（[PR #21](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/21)、[Issue #19](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/19)）。
- 正本: [評価 API と検証記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/8c139134ee6a9f28645152e2f83ac83f49f330dc/docs/m2_01_evaluation.md)。

観測のみの選別結果に対し真値を事後照合し、真偽分類・欠測、指標の分子と分母、全適格対、競合、5種の遅延分布を集計する。
適用外の真値依存項目は null とし、観測計数を保持する。
マージ後の標準 make test は363件合格。
独立参照・変種検証、小規模結合と seed 42・1窓の計画規模スモークを確認した。
CLI と CSV/JSON は M2-02、正式統計試行と不確かさは M2-03、発表図は M2-04。
次の課題は [成果・ロードマップ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/Project-Status-and-Roadmap) を参照。
