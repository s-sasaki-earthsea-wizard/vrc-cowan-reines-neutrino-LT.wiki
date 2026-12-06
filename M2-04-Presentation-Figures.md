# M2-04: Python 発表用グラフ F3〜F6

- 状態: **作成・レビュー・マージ済み**（[PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（マージ済み、[947d4a4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/947d4a41afe642e5a7222cff7f27ad4f9564d8a2)））。
- 作成日: 2026-12-05（JST）。
- 正本: [作図記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m2_04_presentation_figures.md)、[作図スクリプト](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/scripts/make_figures.py)、[M2-03 集計](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/data/results/formal-v1/aggregate.json)。

F3 は手製の模式例、F4〜F6 は [正式試行](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-03-Formal-Numerical-Experiments) の集計から生成した。
Python 理想合成モデルの図であり、史実の波形・実測値ではない。
1920×1080（16:9）の日本語 PNG と文字をパス化した SVG を用意した。

| 図 | 説明 | ファイル（main 版） |
| --- | --- | --- |
| F3 | 二槽の波形（同じ縦軸スケール）と孤立ヒット除外・時間窓 | [PNG](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/slides-jp/assets/images/F3_waveform_and_windows.png) / [SVG](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/slides-jp/assets/images/F3_waveform_and_windows.svg) |
| F4 | 生成遅延、窓打ち切り、背景混在での真偽別受理分布 | [PNG](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/slides-jp/assets/images/F4_delay_distributions.png) / [SVG](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/slides-jp/assets/images/F4_delay_distributions.svg) |
| F5 | E02 の全適格対 X と一対一受理 K、E03 の理論受理率・厳密二項予測範囲 | [PNG](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/slides-jp/assets/images/F5_reference_checks.png) / [SVG](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/slides-jp/assets/images/F5_reference_checks.svg) |
| F6 | 真受理率・純度・誤ペア数、3 seed の結果と試行間 SD | [PNG](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/slides-jp/assets/images/F6_mixed_tradeoff.png) / [SVG](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/slides-jp/assets/images/F6_mixed_tradeoff.svg) |

F4 は不均一幅ビンについて各分布の固有母数で正規化した相対度数であり、確率密度ではない。
F6 の平均±標本 SD は seed 間のばらつきの記述であり、母平均の信頼区間ではない。
16→32 µs の受理率低下と純度低下を隠さず、試した窓の中から普遍的な最適窓を断定しない。

## 再生成と検証

保存済み集計から作図するため、生データの再生成は不要。
4図の PNG を目視確認し、別の出力先への再生成で全8ファイルのバイト一致を確認した。
レビュー対応で F4 の真偽比でない旨の注記、F5 のペア数表記、F6 の中立色の共通凡例を改善した。
修正後の全8ファイルの再生成一致と F4〜F6 の目視確認も完了した。
F3〜F6 は [PR #25](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/25) で [Python 版スライド下書き](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/205d0497f005140e3f9c17d0882aee09a6e42b5f/slides-jp/index.html) に配置された。
E05 の [発表図 F7](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/slides-jp/assets/images/F7_positron_response.png) は [PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26) でマージ済み。
標準版の本編への配置は M5-03、VRChat 会場での表示確認は M5-05 に残る。
