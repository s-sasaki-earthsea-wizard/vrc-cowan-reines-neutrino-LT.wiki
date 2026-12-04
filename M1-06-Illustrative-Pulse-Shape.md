# M1-06: 模式的なパルス波形

- 状態: 実装・レビュー済み（[PR #20](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/20)、main）
- 正本: [表示モデル・API と検証記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/5170273f671cc9301b7bd7d3256eab2ff3534f5a/docs/m1_06_pulse_shape.md)

一観測区間の指定槽の観測ヒットから説明用の波形を描画する。
実測応答ではなく、観測エネルギーに対応する模式振幅を持つ線形立ち上がり・指数減衰を加算する。
波形は離散ヒットの選別に使わない。
レビュー対応後の全301件合格、模式 PNG の通常・最適化実行で一致を確認済み。
両槽の振幅スケールを統一した正式な F3 は [M2-04](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-04-Presentation-Figures) に作成済み（[PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（[269382d](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/269382d3f1fd99b41f66571806d01508aaeec3d1)、レビュー中・未マージ））。
