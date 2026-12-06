# M2-03: E01〜E04 正式数値実験と統計判定

- 状態: **実行・レビュー・マージ済み**（[PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（マージ済み、[947d4a4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/947d4a41afe642e5a7222cff7f27ad4f9564d8a2)））。
- 実行日: 2026-12-05（JST）。
- 正本: [正式数値実験報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/e618bbfefbba8df5cc33d61c0ffe776a6af98592/docs/m2_03_formal_experiments.md)、[集計 JSON](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/data/results/formal-v1/aggregate.json)、[実験ドライバ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/scripts/run_formal_experiments.py)。
- 判定基準: [M0-02 数値モデル設計](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/python_coincidence_model.md)。

## 正式試行の結果

事前指定した seed 42/43/44、窓幅 1/2/4/8/16/32 µs を変更せず、12 生成実行・54 窓別選別を正常完了した。
τ=4 µs の Python 理想合成モデルであり、実測値ではない。
E01〜E03 は事前統計判定を全て満たし、E04 は決定的な整合条件を満たした。

| 実験 | 記録した要点 |
| --- | --- |
| E01 | 300,000 標本、平均 4.00749 µs、Gamma 和と CDF/DKW の両判定に合格 |
| E02 | 全6窓の X の ±4 SD 判定に合格、W=32 µs で X=3,835・C=28・K=3,807 |
| E03 | 全6窓で厳密な二項整数予測範囲内、競合・誤ペアは0 |
| E04 | 件数保存・真偽適格対上限・非再利用等を全窓で確認 |

E04 では窓を 16→32 µs に広げると、真の適格対は547件増えた一方で真受理は303件減った。
真受理率は 95.04%→94.03%、純度は 59.52%→42.68%、誤ペア数は 19,373→37,861 件（3 seed 合計）。
合成モデルでの競合の影響を示し、史実の最適窓や厳密な純度の理論式を主張するものではない。
E04 に純度・効率の統計的一致判定は設定していない。

## 再現性と残作業

正式試行の観測と真値を分離し、窓掃引では同じ生成データを再利用した。
SciPy 1.18.1 で Gamma・二項分布の確率と予測範囲を求め、各 seed のカウント・分母・標本 SD・解析参照・判定・実行時のソース SHA-256 を保存した。
生 CSV は Git 管理外、集計と条件は PR に含める。
レビュー対応後に全12実行・54選別を再実行し、114生CSVのハッシュ・全12集計と分布・provenanceを除く全メタデータと合算結果が初回と一致した。
標準 make test は399件合格し、補強したテストは旧28件をすり抜けた7変種をすべて検出した。
初回来歴を変更せず、実行時ソース SHA-256 は [初回レビュー対象版](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/269382d3f1fd99b41f66571806d01508aaeec3d1) と一致することを確認した。
軽微7件に対応し、任意2件は [後続課題](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/e618bbfefbba8df5cc33d61c0ffe776a6af98592/docs/m2_03_formal_experiments.md?plain=1#L181-L184) として記録した。
正式試行専用ドライバは変更せず、後続の [M2-02: 汎用 CLI と共通データ入出力](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-02-Simulation-IO) で互換性方針を定めて全12実行・54選別の読み戻しを検証した（[PR #24](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/24)（マージ済み、[e618bbf](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/e618bbfefbba8df5cc33d61c0ffe776a6af98592)））。
正式データ163ファイルの SHA-256 は読み戻し検証前後で一致。
PR #22 の metadata 拡張互換性の後続指摘は M2-02 マージ後に[返信・解決](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22#discussion_r4816309191)した。
Gamma の上側 isf に関する任意指摘は将来の課題として残る。
発表図は [M2-04](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-04-Presentation-Figures)、全体の進捗は [成果・ロードマップ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/Project-Status-and-Roadmap) を参照。
