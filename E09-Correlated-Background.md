# E09 相関背景と原子炉 ON/OFF の差引き

**レビュー中・main には未マージ（2026-12-21 JST）**。
実装・集計・図は [PR #30](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/30) の [50480d1](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/50480d19320babbc0276988cdbc96580b0301fe6) で確認した。
正本は検証報告と合算データ。[計画と事前の予想](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/docs/e09_correlated_background_plan.md)・[検証報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/docs/e09_correlated_background_results.md)・[合算データ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/data/results/e09-v1/aggregate.json)

## 問いと条件

遅延同時計測だけでは除けない「信号と同じ遅延を持つ偽の対」（相関背景）を、Python の理想モデルに足した。
信号 100 Hz、独立背景の候補 各 2,000 Hz、τ = 4 µs、100 s × 3 シードは [M2-03 の E04](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-03-Formal-Numerical-Experiments) と同じで、相関背景にも τ = 4 µs を与えた。
選別器には真値を渡さず、E04 と同じ一対一の選別で W = 1〜32 µs を数えた。
(a) 相関背景 25 Hz・100 Hz で純度と Δt を調べ、(b) 原子炉の ON と OFF を独立なシードで生成して ON − OFF を差し引いた。
合成モデルの結果で、1956 年の装置の背景の率ではない。

## 結果

![窓幅を 1 から 32 µs に変えたときの純度。相関背景なし（E04）は 84% から 43% に下がる。相関背景 25 Hz は 69% から、100 Hz は 45% から下がり、それぞれ上限の 80% と 50% を超えない](https://raw.githubusercontent.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/50480d19320babbc0276988cdbc96580b0301fe6/slides-jp/assets/images/correlated_purity.png)

図は `e09-v1` と `formal-v1` の E04 の集計から作った。

- **窓を狭めても、純度は上限 r_s/(r_s + r_c) を超えなかった。** 相関背景 100 Hz では 29〜45%（上限 50%）、25 Hz では 38〜69%（上限 80%）で、事前の予想とほぼ一致した。
- **相関背景の対は、本物の対と同じ割合で受理され、Δt の分布でも区別できなかった**（受理率の差は 12 通りすべて 3 標準誤差以内、KS 検定の p は 0.19 以上）。
- **ON − OFF で、炉と無関係な相関背景は統計誤差の範囲で消えた**（全窓で \|z\| ≤ 0.91）。
- **炉に連動する相関背景は差引きの後も残った。** W = 8 µs で 21.35 Hz で、事前の予想（約 21 Hz）どおりだった。
- **観測量だけで見積もった偶発 Â を引くと、W ≥ 16 µs で偶発を引きすぎた。** 事前の判定 b2・b3 は W = 16、32 µs で不合格になり、W ≤ 8 µs では全判定が合格した。

| 判定 | 内容 | 結果 |
| --- | --- | --- |
| 確認 | 相関なしの設定が保存済みの E04 と CSV・計数ともに一致 | 合格（3 シード） |
| a1・a2 | 相関背景と本物の対の受理率・Δt の分布が一致 | 合格（各 12/12） |
| b1 | 炉と無関係な相関背景が ON − OFF で消える | 合格（12/12） |
| b2 | 炉連動なしで、偶発を引いた差が本物の対の率と 3σ 以内 | **不合格**（W = 16、32 µs） |
| b3 | 炉連動ありで、残りが炉連動の対の率と 3σ 以内 | **不合格**（W = 16、32 µs） |

不合格の原因は正式試行の後に診断し、判定は書き換えていない。
Â は真の偶発を 5〜15% 多く見積もっていた。
一対一の選別では即発 1 個が組める遅延は 1 個だけであることと、信号・相関背景の即発が先に自分の相手と組むことを、Â が考えていないためとみられる。
二つの寄与の切り分けと、より良い推定法は試していない。[事後の診断](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/docs/e09_correlated_background_results.md#偶発を引きすぎた理由事後の診断)

## 検証と再現

- 相関背景なしの設定で、保存済みの `formal-v1` の E04 の CSV（シードごとに 11 ファイル）と計数が 3 シードとも一致した。
- 合算データの 108 項目を、集計コードを通さない SQLite の数え直しと照合し、すべて一致した。
- 相関背景の親事象の数は、率 × 時間のポアソン分布と 4σ 以内で一致した（5/5）。
- 生データ（約 1.5 GB）は Git の管理外で、合算データに SHA-256 を記録した。[再現手順](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/simulation/README.md#e09-を再現するpython)
- 原子炉の ON/OFF で独立背景の率が変わる効果、不感時間、分解能は入れていない。[読み取れないこと](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/50480d19320babbc0276988cdbc96580b0301fe6/docs/e09_correlated_background_results.md#読み取れないこと)
