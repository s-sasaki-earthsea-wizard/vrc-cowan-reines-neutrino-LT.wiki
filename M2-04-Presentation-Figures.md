# M2-04: Python 発表用グラフ F3〜F6

- 状態: **レビュー中の発表図・未マージ**（[PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（[269382d](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/269382d3f1fd99b41f66571806d01508aaeec3d1)、レビュー中・未マージ））。
- 作成日: 2026-12-05（JST）。
- 正本候補: [作図記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/269382d3f1fd99b41f66571806d01508aaeec3d1/docs/m2_04_presentation_figures.md)、[作図スクリプト](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/269382d3f1fd99b41f66571806d01508aaeec3d1/scripts/make_figures.py)、[M2-03 集計](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/269382d3f1fd99b41f66571806d01508aaeec3d1/data/results/formal-v1/aggregate.json)。

F3 は手製の模式例、F4〜F6 は [正式試行](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-03-Formal-Numerical-Experiments) の集計から生成した。
Python 理想合成モデルの図であり、史実の波形・実測値ではない。
1920×1080（16:9）の日本語 PNG と文字をパス化した SVG を用意した。

| 図 | 説明 | ファイル（レビュー版） |
| --- | --- | --- |
| F3 | 二槽の波形（同じ縦軸スケール）と孤立ヒット除外・時間窓 | [PNG](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/269382d3f1fd99b41f66571806d01508aaeec3d1/slides-jp/assets/images/F3_waveform_and_windows.png) / [SVG](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/269382d3f1fd99b41f66571806d01508aaeec3d1/slides-jp/assets/images/F3_waveform_and_windows.svg) |
| F4 | 生成遅延、窓打ち切り、背景混在での真偽別受理分布 | [PNG](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/269382d3f1fd99b41f66571806d01508aaeec3d1/slides-jp/assets/images/F4_delay_distributions.png) / [SVG](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/269382d3f1fd99b41f66571806d01508aaeec3d1/slides-jp/assets/images/F4_delay_distributions.svg) |
| F5 | E02 の全適格対 X と一対一受理 K、E03 の理論受理率・厳密二項予測範囲 | [PNG](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/269382d3f1fd99b41f66571806d01508aaeec3d1/slides-jp/assets/images/F5_reference_checks.png) / [SVG](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/269382d3f1fd99b41f66571806d01508aaeec3d1/slides-jp/assets/images/F5_reference_checks.svg) |
| F6 | 真受理率・純度・誤ペア数、3 seed の結果と試行間 SD | [PNG](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/269382d3f1fd99b41f66571806d01508aaeec3d1/slides-jp/assets/images/F6_mixed_tradeoff.png) / [SVG](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/269382d3f1fd99b41f66571806d01508aaeec3d1/slides-jp/assets/images/F6_mixed_tradeoff.svg) |

F4 は不均一幅ビンについて各分布の固有母数で正規化した相対度数であり、確率密度ではない。
F6 の平均±標本 SD は seed 間のばらつきの記述であり、母平均の信頼区間ではない。
16→32 µs の受理率低下と純度低下を隠さず、試した窓の中から普遍的な最適窓を断定しない。

## 再生成と検証

保存済み集計から作図するため、生データの再生成は不要。
4図の PNG を目視確認し、別の出力先への再生成で全8ファイルのバイト一致を確認した。
PR 作成時の SVG 行末空白正規化後の再生成一致も確認済み。
スライドへの配置は M2-05、VRChat の会場距離での表示確認は M5-05 の残作業。
