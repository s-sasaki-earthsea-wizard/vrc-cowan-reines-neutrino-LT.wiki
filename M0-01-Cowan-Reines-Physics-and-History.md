# ライネス＝コーワン実験の物理と史実

- 調査日: 2026-11-29
- 対応タスク: [M0-01 / Issue #1](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/1)
- 正本: [docs/physics_notes.md (main)](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/main/docs/physics_notes.md)
- レビュー修正版: [PR #6](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/6) / [参照版 4239dbd](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/4239dbdc4e7d8f7490a15a24e791c35e5eb2960b/docs/physics_notes.md)

本ページは調査結果の要約と出典を掲載する。上記 PR のマージまでは参照版を参照し、マージ後は main の正本を参照する。詳細な数値、条件、図、出典の該当箇所は正本に記録する。

## 調査結果

- 1953 年の Hanford 実験では Cd 添加液体シンチレータが標的・検出媒体を兼ね、1956 年の Savannah River 実験では水標的と検出槽を分離した。1956 年型を今回のモデルの参照対象とする。[1953 年報告](https://doi.org/10.1103/PhysRev.92.830)、[1956 年報告](https://doi.org/10.1126/science.124.3212.103)
- 逆ベータ崩壊の閾値は約 1.806 MeV。陽電子の二光子消滅では各光子のエネルギーが約 0.511 MeV となるが、検出槽のパルス高さと同一ではない。[Vogel & Beacom (1999), Appendix A](https://arxiv.org/pdf/hep-ph/9903554)、[NIST CODATA](https://physics.nist.gov/cgi-bin/cuu/Value?mec2mev)
- 1956 年型は主に対消滅ガンマ線から即発信号を得る。中性子捕獲に対応する遅延信号も、当時の報告にある総放出エネルギー約 9.1 MeV と検出器への付与エネルギーを区別する。歴史的な時間窓は測定条件によって異なり、平均捕獲時間を表すものではない。[1960 年詳細報告, pp. 159–173](https://journals.aps.org/pr/pdf/10.1103/PhysRev.117.159)
- 検出の確証は遅延同時計測だけでなく、エネルギー分布、原子炉稼働状態や標的に対する依存性などの対照測定に基づく。[1956 年原論文 PDF（講義アーカイブ）](https://www.nssp.uni-saarland.de/lehre/Vorlesung/Kernphysik_SS19/History/Papers/Cowan_Reines.pdf)、[Reines のノーベル講演](https://www.nobelprize.org/uploads/2018/06/reines-lecture.pdf)

## 後続タスクへの引き継ぎ

M0-02 では理想モデルの時定数、背景率、観測エネルギーと選別条件を決める。M0-03 では入出力の単位・観測量・真値の契約を定める。M3 以降は標的槽と検出槽を分けた簡略モデルを用い、付与エネルギーと時刻を評価する。歴史的なデータの数値化・再フィットは未実施である。
