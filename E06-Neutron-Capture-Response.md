# E06 中性子の捕獲と遅延応答

**正式 3 シードで検証済み・main にマージ済み（2026-12-14 JST）**。
実装、集計、再現手順は [PR #27](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/27) で [main c700b55](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/c700b55cc9aa0e3606c2247010a6f4eaf2cca877) に取り込んだ。
正本は検証報告と合算データを参照。[検証報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/docs/e06_neutron_response_results.md)・[合算データ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/data/results/e06-v1/aggregate.json)

## 条件と結果

E05 と同じ三槽の簡略検出器の標的内で、10 keV の中性子を一様・等方的に 1 個ずつ生成した。
Geant4 11.4.3 と G4NDL 4.7.1 でシード 10601・10602・10603 を各 10,000 件実行した。
一次中性子が捕獲された割合と捕獲光子に由来する槽へのエネルギー付与を、それぞれ全生成数に対して集計した。

| 指標 | 件数 | 全生成に占める割合 |
| --- | ---: | ---: |
| 一次中性子の捕獲 | 26,285 / 30,000 | 87.62% |
| Cd による捕獲 | 13,528 / 30,000 | 45.09% |
| 捕獲ガンマ線由来の両槽へのエネルギー付与 | 12,167 / 30,000 | 40.56% |

Cd に捕獲された事象では、生成から捕獲までの中央値は 38.77 µs だった。
時刻はシミュレーションの捕獲真値で、槽への付与は観測閾値や同時計測窓をかける前の診断量として扱う。
捕獲ガンマ線の応答と遅延ペアの選別は、実装計画でそれぞれ E06 と E07 に対応する。[実験計画](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/docs/implementation_plan.md)

## 検証と再現

予備試行を同じシードで再実行して出力4表と条件の一致を確認し、正式3シードの捕獲・槽別件数を SQLite で独立に照合した。
同じ Docker イメージで E05 の保存済みスモーク出力5表を再現し、既存の Python 回帰試験は 546 件すべて合格した。
輸送・予備試行・正式集計のコマンドを公開した。[再現手順](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/simulation/README.md#e06-を再現する)
捕獲時刻と槽への付与の図 F7b は [PR #28](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/28) でマージした。[F7b](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/6d1346ddaa73779be5e1a5e3c900d655cfc2c222/slides-jp/assets/images/F7b_neutron_capture.png)
本編への採用はスライド準備で扱う。[発表までの残タスク](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/Project-Status-and-Roadmap#5-発表までの残タスク)
Cd の量だけを変えた続きの実験は [E10](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E10-Cadmium-Dependence) に記録した。

## 同位体ごとの登録をやめた確認（レビュー中）

**main には未マージ（2026-12-21 JST）**。[PR #30](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/30) の [50480d1](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/50480d19320babbc0276988cdbc96580b0301fe6) で確認した。[検証報告の付録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/docs/e06_neutron_response_results.md#付録-同位体ごとの登録をやめた確認2026-12-21)・[集計](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/data/results/e06-natural-check/summary.json)

Geant4 11.4.3 の HP 捕獲は、複数の同位体を持つ元素で、捕獲する同位体を存在比だけで選ぶ（Bugzilla 2782、11.5.0 で修正）。
E06 は回避のため、標的の Cd と Cl を同位体ごとの成分として登録している。
回避策を外し、天然組成の元素のまま同じシードを輸送して、熱領域の Cd 捕獲に占める Cd-113 を数え直した。

| 標的の登録 | シード・件数 | 熱領域の Cd 捕獲のうち Cd-113（Wilson 95% 区間） | 遅延の条件を満たした割合 |
| --- | --- | ---: | ---: |
| 天然組成の元素 | 9061・1,000 | 18/206（8.74%、5.60〜13.39%） | 17.1% |
| 天然組成の元素 | 10601・10,000 | 282/2,234（12.62%、11.31〜14.06%） | 17.77%（17.03〜18.53%） |
| 同位体ごとの成分（E06 の既定） | 10601・10,000 | 2,151/2,153（99.91%） | 22.87%（22.06〜23.70%） |

- 回避策を外すと、Cd-113 の割合は天然存在比 12.22% と区間内で一致した。断面積が同位体の選択に効いていない、という不具合の説明どおりである。
- 以前のメモにあった 8.74% は、1,000 件の予備試行の値だった。同じシード 9061 で再実行すると `events.csv` のデータ行が当時と一致し、18/206 が再現した。
- 遅延の条件（E10 と同じ定義）を満たした割合は、回避策ありの 22.87% に対し、なしでは 17.77% に下がった。Cd の捕獲の数はほぼ同じで、捕獲する同位体の内訳の違いによる差である。
- Geant4 11.5 で天然組成のまま実行する確認はしていない。[再現手順](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/simulation/README.md#e06-の同位体ごとの登録をやめた確認)
