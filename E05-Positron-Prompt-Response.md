# E05 陽電子の即発応答

**main にマージ済み**（[PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26)、[1601555](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/160155515d5718432a7ee0ee60ca63aa96b9e5a0)）。

標的内で一様・等方的に 2.0 MeV の陽電子を生成したところ、**30,000 件のうち 4,935 件（16.45%、Wilson 95% 信頼区間 16.03〜16.87%）**で即発候補が一つ以上成立した。[検証報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/docs/e05_positron_response_results.md)
分母には両槽の付与がゼロだった 1,513 件も含む。[3 シードの合算](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/data/results/e05-v1/aggregate.json)

| 条件 | イベント数 |
| --- | ---: |
| 生成して輸送を完了 | 30,000 |
| 左右の槽に付与あり | 17,134 |
| 同じ 0.125 µs ビンに左右の付与あり | 17,134 |
| そのビンで左右とも 0.15〜0.50 MeV | 4,935 |

この条件では、両槽に付与があったイベントはすべて同じ時間ビンにも入り、そのうち 28.80% が両槽のエネルギー条件を通った。[発表図 F7](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/slides-jp/assets/images/F7_positron_response.png)
この割合は簡略検出器の即発段階についてのモデル推定値で、信頼区間は 3 シードの標本誤差を表す。[事前計画](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/docs/e05_positron_response_plan.md)

Geant4 11.4.3 の静止陽電子 100 件で二光子のエネルギー・方向を検算し、独立した SQL 集計でも正式 3 シードすべての成立件数を再現した。[検証報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/docs/e05_positron_response_results.md)
Docker ビルドから輸送、共通 v1 バンドルの検証、F7 の生成までのコマンドを公開している。[再現手順](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/simulation/README.md)

飛行中消滅・槽別付与・ヒストグラム端・変換 CLI の回帰テストを追加し、全 546 件が合格した。[回帰試験の記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/docs/e05_positron_response_results.md)
