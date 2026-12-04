# M1-02: 共通型・設定・乱数系列

- 状態: 実装・レビュー済み（[PR #17](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/17)、main）
- 正本: [設計と検証記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/76480ba891efe2b573ae1ab77494528e9eb683d3/docs/m1_02_common_models.md)
- [ADR-0006](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0006-Common-Models-Config-RNG)

観測・真値の分離、不変の共通型、run 内参照検証、生成設定・選別条件と乱数系列を提供する。
seed と experiment_id の入力語の曖昧さを防ぐ制約をレビューで追加し、既定の試行系列を維持した。
CSV/JSON の往復・実行メタデータの保存は M2-02。
