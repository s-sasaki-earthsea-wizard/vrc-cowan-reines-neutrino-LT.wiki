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
発表用の図と本編への採用はスライド準備で扱う。[発表までの残タスク](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/Project-Status-and-Roadmap#5-発表までの残タスク)
