Welcome to the vrc-cowan-reines-neutrino-LT wiki!

調査・設計・ADR の詳細は [リポジトリの docs](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/tree/76480ba891efe2b573ae1ab77494528e9eb683d3/docs) を正本とする。Wiki には要点・出典と正本へのリンクを掲載し、レビュー中の資料は PR と参照版を明記する。

## Architecture Decision Records (ADR)

- [ADR-0001: Python と Geant4 による段階的な実装・数値実験](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0001-Implementation-and-Experiment-Plan) — Proposed (2026-11-29)

- [ADR-0002: Python 遅延同時計測モデルの設計と事前検証](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0002-Python-Delayed-Coincidence-Model) — Accepted (2026-11-29)

- [ADR-0003: Python と Geant4 の共通データ契約](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0003-Common-Data-Format) — Proposed (2026-11-30)

- [ADR-0004: 開発環境の分離](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0004-Development-Environment) — Proposed（環境調査マージ済み） / [PR #11](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/11)
- [ADR-0005: LT の主題と段階的な構成](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0005-Talk-Goals-and-Scope) — Proposed / マージ済み [PR #12](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/12)

- [ADR-0006: 共通型・設定・乱数系列](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0006-Common-Models-Config-RNG) — Accepted / マージ済み [PR #17](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/17)

## Research Notes

- [M0-01: ライネス＝コーワン実験の物理と史実](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-01-Cowan-Reines-Physics-and-History) — 2026-11-29

## Design Notes

- [M0-02: Python 遅延同時計測モデルと事前検証条件](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-02-Python-Delayed-Coincidence-Model) — 2026-11-29
- [M0-03: Python / Geant4 共通データ形式（v1）](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-03-Common-Data-Format) — 2026-11-30

- [M0-04: 開発・数値実験環境調査](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-04-Development-Environment) — 調査マージ済み・M1-01 環境整備済み (2026-12-02)
- [M0-05: LT のゴールと構成案](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-05-Talk-Outline) — 中間ベースライン・議論継続（30 分・2027 年 1 月中旬以降予定、Python 優先） (2026-12-02)

## Python Implementation

- [M1-01: Python workspace 環境整備](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/76480ba891efe2b573ae1ab77494528e9eb683d3/docs/development_environment.md) — マージ済み [PR #14](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/14)
- [M1-02: 共通型・設定・乱数系列](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M1-02-Common-Models-Config-RNG) — マージ済み [PR #17](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/17)
- [M1-03: 信号・背景生成器](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M1-03-Signal-and-Background-Generation) — マージ済み PR #17
- [M1-04: 観測候補の形成と遅延同時計測](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M1-04-Coincidence-Selection) — マージ済み [PR #16](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/16)
- [M1-05: 選別の決定的テストと生成器との結合](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M1-05-Selection-Tests) — マージ済み PR #16

M1-06 はレビュー対応済み・未マージの [PR #20](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/20)（[レビュー対応版](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/2265df0752a34ccbabb9fea2d28b47b1ceab6942/docs/m1_06_pulse_shape.md)）。
M2-01 は実装前の [Draft PR #21](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/21)（[設計ドラフト版](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0e750d211041ad040896102ac815a749ca2c48b2/docs/m2_01_evaluation.md)）。
いずれも未マージであり、正本索引への追加はマージ後。

## Development Guide

- 共通開発・AI 支援規約（マージ済み）: [PR #10](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/10)、[AGENTS.md @ 76480ba](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/76480ba891efe2b573ae1ab77494528e9eb683d3/AGENTS.md)
