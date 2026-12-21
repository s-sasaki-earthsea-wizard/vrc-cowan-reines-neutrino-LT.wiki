# E10 Cd の量と遅延時間

**main にマージ済み**（[PR #29](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/29)、[6d1346d](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/6d1346ddaa73779be5e1a5e3c900d655cfc2c222)）。
正本は検証報告と合算データ。[計画と事前の確認条件](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/6d1346ddaa73779be5e1a5e3c900d655cfc2c222/docs/e10_cadmium_dependence_plan.md)・[検証報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/6d1346ddaa73779be5e1a5e3c900d655cfc2c222/docs/e10_cadmium_dependence_results.md)・[合算データ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/6d1346ddaa73779be5e1a5e3c900d655cfc2c222/data/results/e10-v1/aggregate.json)

## 問いと条件

[E06](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E06-Neutron-Capture-Response) と同じ三槽の簡略検出器で、標的の Cd の量だけを 4 水準（Cd/H = 0、0.00025、0.0025、0.010）に変えた。
E06 の Cd/H は約 0.00025 で、1960 年報告の時間スペクトル解析の条件 Cd/H = 0.010 の約 1/40 にあたる。
標的の中で 10 keV の中性子を一様・等方に生成し、各水準 3 シード × 10,000 件を実行した。
「遅延」は、捕獲ガンマ線に由来する付与が両槽とも正で、その和が 3〜11 MeV のイベントとした。

## 結果

![標的の Cd の量を変えたときの、遅延の条件を満たした中性子の累積割合。Cd なしではほぼ 0% のまま。Cd/H が 0.00025、0.0025、0.010 と増えるほど、早い時刻に立ち上がる](https://raw.githubusercontent.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/6d1346ddaa73779be5e1a5e3c900d655cfc2c222/slides-jp/assets/images/cadmium_dependence.png)

図は `e10-v1` の集計から作った。割合の分母は全生成数（各水準 30,000）で、区間は Wilson 95% 区間。

| Cd/H | 遅延（区間） | 遅延の時刻の中央値 | 80% が出そろう窓 |
| --- | ---: | ---: | ---: |
| 0 | 14（0.05%、0.03〜0.08%） | 169.9 µs | — |
| 0.00025 | 6,834（22.78%、22.31〜23.26%） | 40.55 µs | 116.0 µs |
| 0.0025 | 10,462（34.87%、34.34〜35.41%） | 5.89 µs | 20.3 µs |
| 0.010 | 10,242（34.14%、33.61〜34.68%） | 2.75 µs | 6.7 µs |

- **Cd なしでは、遅延の条件を満たしたのは 0.05% だけだった。** 水素の捕獲ガンマ線（2.2 MeV）は 3 MeV に届かない。
- **Cd を増やすほど遅延は早く出そろい、同じ割合の信号を狭い窓で拾える。** 背景率が同じなら、Cd/H を 0.0025 から 0.010 にすると偶発のペアは約 1/3 になる。
- 80% の窓は正式試行の後に説明のために加えた集計で、計画の判定には含まれない。
- Cd/H = 0.010 の中央値 2.75 µs は、Python の τ = 4 µs の中央値 4 × ln 2 = 2.77 µs とほぼ同じだった。ただし分布の形は同じではなく、計算のほうが遅い側の裾が長い。

| 事前の予想・参照値 | 結果 |
| --- | --- |
| Cd を増やすほど遅延の割合が増える | **外れた**（0.0025 と 0.010 で区間が重なる） |
| Cd を増やすほど時刻が早くなる | 一致 |
| 1960 年報告: Cd/H = 0.010 で 11 µs までに 95% 超が捕獲 | **一致しない**（捕獲のうち 76.72%） |

割合が頭打ちになる理由と、1960 年報告との差の原因は調べていない。[事前の予想・参照値との違い](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/6d1346ddaa73779be5e1a5e3c900d655cfc2c222/docs/e10_cadmium_dependence_results.md#事前の予想参照値との違い)

## 検証と再現

- Cd の量を指定しない実行が保存済みの E06（シード 10601）のネイティブ 4 表とバイト単位で一致することを、正式試行の前に確かめた。最初は密度の計算順による丸めで不一致だったが、直した後に一致した。
- 12 本の捕獲数・遅延の件数と 80% の窓を、集計コードを通さない SQLite の数え直しと照合し、すべて一致した。
- 標的は E06 と同じく同位体ごとの成分で登録した。回避策を外すと遅延の割合が下がることを、E06 の条件で確かめた（レビュー中の [E06 の確認](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E06-Neutron-Capture-Response#同位体ごとの登録をやめた確認レビュー中)）。E10 の水準では確かめていない。
- [再現手順](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/6d1346ddaa73779be5e1a5e3c900d655cfc2c222/simulation/README.md#e10-を再現する)
- 濃い水準の溶液の密度は仮定の値で、実際の水溶液とは照合していない。中性子は 10 keV の単色で、割合と時刻は 1956 年の装置の検出効率や遅延時間ではない。[読み取れないこと](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/6d1346ddaa73779be5e1a5e3c900d655cfc2c222/docs/e10_cadmium_dependence_results.md#読み取れないこと)

E10 の図と結果は、PR #29 でスライドの本編に入れた。[作図記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/6d1346ddaa73779be5e1a5e3c900d655cfc2c222/docs/m2_04_presentation_figures.md)
