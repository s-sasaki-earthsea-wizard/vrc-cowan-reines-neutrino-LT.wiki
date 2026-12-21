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

## その後に加えた図

- E05・E10 の図を含むスライド初稿用の図は [PR #29](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/29) でマージした。[作図記録（main 6d1346d）](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/6d1346ddaa73779be5e1a5e3c900d655cfc2c222/docs/m2_04_presentation_figures.md)
- E09・E11・E12 の 5 点（`correlated_purity`、`correlated_delta_t`、`on_off_subtraction`、`external_neutron_shield`、`muon_veto`）は [PR #30](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/30) でレビュー中（未マージ）。二度描いた PNG・SVG がバイト単位で一致し、既存の図は変わっていないことを確かめた。スライドへの配置はまだしていない。[作図記録（50480d1）](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/docs/m2_04_presentation_figures.md)
- 各図の結果は [E09](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E09-Correlated-Background)・[E11](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E11-External-Neutron-Shield)・[E12](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E12-Cosmic-Muon-Veto) を参照。
