# E11 外から入る中性子と水素を含む遮蔽

**レビュー中・main には未マージ（2026-12-21 JST）**。
実装・集計・図は [PR #30](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/30) の [50480d1](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/50480d19320babbc0276988cdbc96580b0301fe6) で確認した。
正本は検証報告と合算データ。[計画と事前の予想](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/docs/e11_external_neutron_shield_plan.md)・[検証報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/docs/e11_external_neutron_shield_results.md)・[合算データ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/data/results/e11-v1/aggregate.json)

## 問いと条件

原子炉から漏れて外から入る中性子が、標的の Cd に捕まって遅延信号に見えるものを作るか、外側の遮蔽でそれがどれだけ減るかを Geant4 で調べた。
1956 年の実験は、水を含ませたおがくずの袋（密度 0.5 g/cm³、平均約 40 インチ）を足しても原子炉に由来する信号が減らないことを確かめている。
検出器は [E10](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E10-Cadmium-Dependence) の Cd/H = 0.010 の三槽で、側面に 2 MeV の中性子を平行な線束で入射した。
遮蔽は密度 0.5 g/cm³ の水の板（厚さ 0、500、1,016 mm）で、遮蔽なし・Cd なしの対照を加えた 4 水準を、各 3 シード × 10,000 件実行した。
主な指標は、予備試行の後・正式試行の前に「遅延型の候補（両槽とも正で和が 3〜11 MeV）を含むイベントの割合」に決めた。

## 結果

![遅延型の候補を含むイベントの割合を対数目盛で示した棒グラフ。遮蔽なし 3.0%、遮蔽 500 mm で 0.12%、遮蔽 1,016 mm で 0 件（0.013% 未満）、遮蔽なしで Cd なしでは 0.05%](https://raw.githubusercontent.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/50480d19320babbc0276988cdbc96580b0301fe6/slides-jp/assets/images/external_neutron_shield.png)

図は `e11-v1` の集計から作った。分母はすべて生成した中性子の数（各水準 30,000）で、区間は Wilson 95% 区間。

| 水準 | 遅延型の候補 | 遮蔽なしとの比（95% 区間） | 偽のペア（W = 32 µs） |
| --- | ---: | ---: | ---: |
| 遮蔽なし | 895（2.98%、2.80〜3.18%） | 1 | 1（0.003%） |
| 遮蔽 500 mm | 37（0.123%、0.090〜0.170%） | 0.041（0.030〜0.057） | 0 |
| 遮蔽 1,016 mm | 0（0〜0.013%） | < 0.0043 | 0 |
| Cd なし | 15（0.050%、0.030〜0.083%） | 0.017（0.010〜0.028） | 0 |

- 遮蔽なしの遅延型の候補は、ほとんど（895 件中 862 件）が標的の Cd-113 による捕獲だった。
- 遮蔽で減速した中性子の多くは遮蔽の水素に捕まるか外へ出て、検出器まで届いたものは数百 µs 遅れた。
- 偽のペア（即発型の候補の後に遅延型の候補が続くイベント）は、遮蔽なしの W ≥ 8 µs で 1 件だけだった。

| 事前の予想 | 結果 |
| --- | --- |
| 遮蔽なしの遅延型の候補は 5〜15% | **外れた**（2.98%） |
| 偽のペアは遮蔽なしでも 1% 以下 | 一致 |
| 500 mm で約 1/10（1/30〜1/3） | 範囲内（1/24） |
| 1,016 mm で 1/10 より強く減る | 一致（0 件） |
| Cd なしは Cd/H = 0.010 の 1/10 以下 | 一致（1/60） |

遮蔽なしの予想が外れたのは、標的に入った中性子が 13.7% だけで、多くが槽のキシレンの水素に捕まるか外へ出たためである。[予想との違い](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/docs/e11_external_neutron_shield_results.md#予想との違い)

## 検証と再現

- 新しいイメージで、既定の E05・E06・E10 の出力がバイト単位で一致することを、正式試行の前に確かめた。
- 予備試行は二度実行して一致し、正式と同じイメージで再実行しても 19/1,000 件で同じだった。
- 合算データの 36 項目を SQLite の数え直しと照合し、すべて一致した。
- 熱領域の Cd 捕獲に占める Cd-113 は、遮蔽なしの 3 本で 288/290、283/283、289/289 だった（事前条件は 100 件以上・95% 以上）。遮蔽ありの 6 本は熱領域の Cd 捕獲が 100 件未満で対象外だったが、すべて Cd-113 だった。
- 標的は E06・E10 と同じく、Geant4 11.4.3 の捕獲の不具合を避けるため同位体ごとの成分で登録した。[E06 の確認](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E06-Neutron-Capture-Response#同位体ごとの登録をやめた確認レビュー中)
- 生データは Git の管理外で、合算データに SHA-256 を記録した。[再現手順](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/simulation/README.md#e11e12-を再現する)
- 中性子は単色・平行・一つの面だけで、割合は 1956 年の背景の率ではない。遮蔽におがくずの炭素・酸素は入れていない。減衰の予想に使った除去断面積は一次資料で確認していない。[読み取れないこと](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/docs/e11_external_neutron_shield_results.md#読み取れないこと)
