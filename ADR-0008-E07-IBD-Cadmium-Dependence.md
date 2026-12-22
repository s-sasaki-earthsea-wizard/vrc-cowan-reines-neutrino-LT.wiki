# ADR-0008: E07 で逆ベータ崩壊の事象を追跡し、Cd の量による時間差の変化を調べる

- 日付: 2026-12-21
- ステータス: Accepted（2026-12-22）
- 正本: [ADR-0008](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0e96f807db80d2acc33b897bd55438b2030ad815/docs/adr/0008-e07-ibd-cadmium-dependence.md)
- 反映済み PR: [PR #31](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/31)（ADR と計画）、[PR #32](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/32)（実装と結果）、[PR #33](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/33)（Cd-113 の追加の計算、#32 に取り込み）
- E07: [計画](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0e96f807db80d2acc33b897bd55438b2030ad815/docs/e07_ibd_cadmium_plan.md)・[結果](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0e96f807db80d2acc33b897bd55438b2030ad815/docs/e07_ibd_cadmium_results.md)・[合算データ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0e96f807db80d2acc33b897bd55438b2030ad815/data/results/e07-v1/aggregate.json)
- 追加の計算: [計画](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0e96f807db80d2acc33b897bd55438b2030ad815/docs/e07_cd113_substitution_plan.md)・[結果](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0e96f807db80d2acc33b897bd55438b2030ad815/docs/e07_cd113_substitution_results.md)・[合算データ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0e96f807db80d2acc33b897bd55438b2030ad815/data/results/e07-cd113-v1/aggregate.json)

## 背景

1956 年の速報は、二つ目の光が中性子の捕獲によることを、Cd の量への依存で確かめた。
Cd の濃度を 2 倍にすると時間差の分布は予想どおりにずれ、信号の頻度は増えなかった。Cd を除くと、原子炉に伴う信号は消えた。[物理メモ「Cd の量を変えた確認」](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0e96f807db80d2acc33b897bd55438b2030ad815/docs/physics_notes.md#cd-の量を変えた確認)
[E10](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E10-Cadmium-Dependence) は中性子だけを標的に置いた計算で、二つの光の時間差も、原子炉の ON/OFF の差引きも扱っていなかった。

## 決定の要点

- 逆ベータ崩壊の陽電子と中性子を、同じ Geant4 イベントで追跡する。
- 標的の Cd/H は、1960 年の詳細報告と同じ 0、0.005、0.010 の 3 水準とし、Cd の量だけを変える。
- 背景を重ねない単独の事象（段階 1）と、背景を重ねた原子炉 ON/OFF の時系列（段階 2）の両方で、共通の選別器を通す。
- 問い、条件、事前の予想、判定は、正式試行の前に計画書で固定する。
- 追加の決定: Cd-113 と Cd-112 を置き換え、Cd-113 の数密度と、それ以外の標的の材料を別々に変える 2×2 の計算を足す。
- 発表の準備とは切り離した追加実験とし、発表には入れない前提で進める。

検討した代替案とトレードオフは正本を参照。

## 結果

![即発から遅延までの時間差の分布。Cd/H = 0.010 は 0.005 より短い側に寄り、0.75〜7 µs の平均は 2.68 µs と 3.02 µs。11〜25 µs ではどちらもほぼ平らで小さい](https://raw.githubusercontent.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/0e96f807db80d2acc33b897bd55438b2030ad815/slides-jp/assets/images/ibd_delay_cadmium.png)

図は `e07-v1` の段階 1 の集計から作った。各水準 10 run、計 100,117 事象で、3 水準とも同じ一次粒子を使った。

| 問い | 結果 | 事前の判定 |
| --- | --- | --- |
| Cd を 2 倍（0.005 → 0.010）にすると、時間差は短くなるか | 0.75〜7 µs の平均が 3.02 µs から 2.68 µs になった | 2 つとも合格 |
| そのとき、対の数は変わるか | 段階 1 で、0.75〜7 µs は 1.014 ± 0.023 倍、0〜30 µs は 0.930 ± 0.019 倍 | **4 つのうち 3 つが不合格** |
| Cd なしで、原子炉に伴う対は消えるか | 0.75〜7 µs の正味の数は −39.8 ± 38.2 件で、偶発だけと区別できない | 2 つとも合格 |

- 対の数は、0.75〜7 µs で増え、0〜30 µs で変わらないと予想したが、外れた。
- 追加の計算では、Cd-113 の数密度を 2 倍にすると 0.75〜7 µs の対は約 1.14 倍に増え、それ以外の材料を 0.010 の水準にすると約 0.89 倍に減った。**対の数がほとんど変わらなかったのは、二つの効果が打ち消し合ったためである。** 追加の計算の判定 7 つはすべて合格した。
- 両方の集計は、集計コードを通さない SQLite の数え直しと一致した。[検算と再現](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0e96f807db80d2acc33b897bd55438b2030ad815/docs/e07_ibd_cadmium_results.md#検算と再現)

## 読み取れないこと

- 当時の 0.005 と 0.010 の測定では、ゲートや遮蔽も一緒に変わった。Cd の量（と、それに伴う密度）だけを変えた E07 は、当時の比較そのものの再現ではない。
- Cd-113 以外の材料の効果が、密度と組成（Cd・Cl）のどちらによるかは分けていない。
- 検出器は簡略化したもので、背景の率は合成値である。絶対の計数率は扱わない。[読み取れないこと](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0e96f807db80d2acc33b897bd55438b2030ad815/docs/e07_ibd_cadmium_results.md#読み取れないこと)
