# E12 宇宙線ミューオンと 3 槽目の veto

**レビュー中・main には未マージ（2026-12-21 JST）**。
実装・集計・図は [PR #30](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/30) の [50480d1](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/50480d19320babbc0276988cdbc96580b0301fe6) で確認した。
正本は検証報告と合算データ。[計画と事前の予想](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/docs/e12_cosmic_muon_veto_plan.md)・[検証報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/docs/e12_cosmic_muon_veto_results.md)・[合算データ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/data/results/e12-v1/aggregate.json)

## 問いと条件

1956 年の装置は、シンチレータ 3 槽（I・II・III）で標的 2 槽（A・B）を挟む 5 層で、3 槽の出力を同時に記録して突き抜ける宇宙線による擬似事象を除いた。
その 5 層を Geant4 で組み、4 GeV のミューオン（μ⁻ と μ⁺ を交互）を上面から cos²θ の天頂角分布で入射した。
上の triad の I と II が同じ 0.125 µs のビンで光ったものを「同時」とし、エネルギーの条件（即発型か遅延型）と、同じビンで III も光ったら除く veto をかけた。
3 シード × 10,000 件を実行した。

## 結果

![I と II が同時に光った 14,968 本を、エネルギーの条件と 3 槽目の veto で 2×2 に分けた表。条件外で veto ありが 7,424 本（24.7%）、条件外で veto なしが 7,540 本（25.1%）、条件を通って veto ありが 0 本、条件を通って veto なしが 4 本（0.013%、残る）](https://raw.githubusercontent.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/50480d19320babbc0276988cdbc96580b0301fe6/slides-jp/assets/images/muon_veto.png)

図は `e12-v1` の集計から作った。分母は生成したミューオンの数（30,000）で、区間は Wilson 95% 区間。

| 量 | 本数 | 割合（区間） |
| --- | ---: | ---: |
| I と II が同じビンで同時 | 14,968 | 49.89%（49.33〜50.46%） |
| 同時のうち III も同時（veto される） | 7,424 | 24.75%（24.26〜25.24%） |
| 同時のうちエネルギーの条件を通る | 4 | 0.013%（0.005〜0.034%） |
| エネルギーの条件を通り、veto されない（残る） | 4 | 0.013%（0.005〜0.034%） |

- **突き抜けるミューオンの同時は、エネルギーの条件でほぼすべて落ちた**（14,968 本中 14,964 本）。I を長く通るミューオンは 11 MeV を大きく超えるためである。
- **veto は同時の約半分（49.6%）を除いたが、エネルギーの条件を通る 4 本は 1 本も除かなかった。**
- ミューオンが II・III に入った割合（48.63%、23.67%）は、直線の幾何による事前の見積もり（48.8%、23.8%）と区間の範囲で一致した。

| 事前の予想 | 結果 |
| --- | --- |
| 同時は約 49% | 一致（49.89%） |
| veto は同時の約半分を除く | 一致（49.60%） |
| エネルギーの条件でほぼすべて落ちる | 一致 |
| 残るのは生成数の 0.1% 以下 | 一致（0.013%） |
| 残るとすれば、ミューオンが作った中性子の捕獲などによる後の遅延型の候補 | **外れた** |

残った 4 本は、ミューオンが I だけに入って側面から出たイベントで、時刻はミューオンの通過と同じビン（t = 0）だった。
I の付与は 3.8〜8.8 MeV と小さく、I の端をかすめて短い距離で抜けたとみられる。
通過した長さと二次粒子の種類は記録していないので、この読みは付与の大きさからの推定である。
ミューオンが作った中性子の捕獲は 30,000 本中 3 本で、残った候補とは関係しなかった。[残った 4 本](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/docs/e12_cosmic_muon_veto_results.md#残った-4-本)

## 検証と再現

- 予備試行は二度実行して一致した。輸送のイメージは E11 と同じで、既定の E05・E06・E10 の出力のバイト一致を先に確かめた。
- 同時・エネルギーの条件・veto・残りの数、ビン単位の 2×2、各層に入った数、捕獲の数を SQLite で数え直し、4 項目（計 14 個の値）すべてが合算データと一致した。
- 生データは Git の管理外で、合算データに SHA-256 を記録した。[再現手順](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/simulation/README.md#e11e12-を再現する)
- ミューオンは 4 GeV の単色・上面入射だけで、空気シャワーや側面から入るものは扱っていない。veto は閾値なしの正の付与で判定した。結果は 1956 年の装置で veto が不要だったことを意味しない。[読み取れないこと](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/docs/e12_cosmic_muon_veto_results.md#読み取れないこと)
