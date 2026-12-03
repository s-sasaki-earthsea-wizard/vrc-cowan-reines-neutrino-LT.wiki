# ADR-0006: 共通型・設定・乱数系列

- ステータス: Accepted（2026-12-02 の方針合意、[PR #17](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/17) で実装・レビュー済み）
- 正本: [ADR-0006](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/76480ba891efe2b573ae1ab77494528e9eb683d3/docs/adr/0006-common-models-config-rng.md)
- 設計: [M1-02](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M1-02-Common-Models-Config-RNG)

観測と評価用真値を不変の別データ型で保持し、実行境界で参照整合性を検証する。
ID の正規化、生成後の一意な ID の割当て、EnergyCuts と GenerationConfig の分離、PCG64 の用途別系列、v1 CSV/JSON の維持を決定した。
具体的な制約・代替案とトレードオフは正本を参照。
