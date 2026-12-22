# ライネス＝コーワン実験 — VRChat 物理学集会 LT

調査・設計・ADR の詳細は [リポジトリの docs](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/tree/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/docs) を正本とする。
Wiki には要点・出典と正本へのリンクを掲載し、レビュー中の資料は PR と参照版を明記する。

## はじめて読む人へ

水槽の両側の波形から一組の信号を探し、1956年の実験チームが偶然の光とどう見分けたのかをたどれる。[ニュートリノをどう見つけた？　二つの光で読み解くライネス＝コーワン実験](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/How-Two-Flashes-Revealed-the-Neutrino)

## 現在の到達点（2026-12-22 JST）

1956 年のライネス＝コーワン実験を題材に、遅延同時計測が反ニュートリノ検出の手掛かりになる理由と限界を説明する。

- M0: 物理・数値モデル・共通データ契約・環境調査は完了、LT 構成のみ議論継続（[#5](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/5)）。
- M1: Python の共通型、生成器、選別器、模式波形の全6タスク完了。
- M2-01: 真値による事後評価を実装・検証・マージ済み（[#21](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/21)）。
- PR #24 マージ時の main（[e618bbf](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/e618bbfefbba8df5cc33d61c0ffe776a6af98592)）の一時ワークツリーで Python テスト **521 件合格**（13.48 s）。
- M2-03 / M2-04: [正式数値実験](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-03-Formal-Numerical-Experiments)・[発表図 F3〜F6](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-04-Presentation-Figures) を作成・検証・レビュー対応済み（[PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（マージ済み、[947d4a4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/947d4a41afe642e5a7222cff7f27ad4f9564d8a2)））。
- M2-02: [M2-02: 汎用 CLI と共通データ入出力](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-02-Simulation-IO) は実装・検証済み（[PR #24](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/24)（マージ済み、[e618bbf](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/e618bbfefbba8df5cc33d61c0ffe776a6af98592)））。
- M2-02 の全10指摘を解決し、正式12実行・54選別の読み戻し再検証と全163ファイルのハッシュ一致を確認した。
- M2-05 の [Python 版スライド下書き](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/205d0497f005140e3f9c17d0882aee09a6e42b5f/slides-jp/index.html) は [PR #25](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/25) でマージ済み。
- [E05 陽電子の即発応答](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E05-Positron-Prompt-Response) は正式 3 シードで検証済み、[PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26) でマージ済み。
- E06 の中性子捕獲と槽への付与は正式 3 シードで検証し、実装と集計を [PR #27](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/27) でマージした。[E06 の検証概要](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E06-Neutron-Capture-Response)
- E06 の捕獲時刻と槽への付与の図 F7b は [PR #28](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/28) でマージした。
- [E10 Cd の量と遅延時間](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E10-Cadmium-Dependence) と、本編 31 枚・付録 13 枚のスライド初稿を [PR #29](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/29) でマージした（[main 6d1346d](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/6d1346ddaa73779be5e1a5e3c900d655cfc2c222)）。
- 遅延同時計測だけでは除けない背景の対照として、[E09 相関背景と ON/OFF の差引き](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E09-Correlated-Background)、[E11 外から入る中性子と遮蔽](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E11-External-Neutron-Shield)、[E12 宇宙線ミューオンと veto](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E12-Cosmic-Muon-Veto) を検証し、E06 の同位体の確認とあわせて [PR #30](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/30) でマージした（[main fcd2f62](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/fcd2f62df379227162f761017493f21515a21d76)）。
- E07 では、逆ベータ崩壊の陽電子と中性子を同じイベントで追跡し、Cd の量による時間差と対の数の変化を調べた。[PR #31](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/31) と [PR #32](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/32) でマージした（[main 0e96f80](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/0e96f807db80d2acc33b897bd55438b2030ad815)）。[ADR-0008 と結果の要約](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0008-E07-IBD-Cadmium-Dependence)

**[成果・検証・今後のロードマップ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/Project-Status-and-Roadmap)** に、全体の進捗と未検証事項、実装の構成、次の課題をまとめている。

main に Python の正式数値実験、汎用 CLI、発表下書きと、Geant4 の陽電子即発応答（E05）・中性子捕獲（E06）・Cd の量への依存（E10）の結果が揃った。[E05 の検証報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/docs/e05_positron_response_results.md)
E01〜E03 の事前統計判定と E04 の決定的整合条件を全て満たした。
レビュー対応後に全12実行・54選別を再実行し、114生CSVと全数値集計が初回と一致した。
合成モデルの結果であり、史実の実測値ではない。
スライドの初稿には E05 と E10 を入れた。次は E09・E11・E12 の図の配置、発表条件の確定と出典確認を並行して進める。[発表までの残タスク](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/Project-Status-and-Roadmap#5-発表までの残タスク)

## 数値実験の結果

どれも合成モデルや簡略検出器の結果で、史実の実測値ではない。

| 実験 | 内容 | 状態 |
| --- | --- | --- |
| [E01〜E04](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-03-Formal-Numerical-Experiments) | Python: 遅延の分布、偶発、受理率、背景混在での窓幅と純度 | マージ済み（[PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)） |
| [E05](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E05-Positron-Prompt-Response) | Geant4: 陽電子の即発応答 | マージ済み（[PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26)） |
| [E06](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E06-Neutron-Capture-Response) | Geant4: 中性子の捕獲と遅延応答 | マージ済み（[PR #27](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/27)、同位体の確認は [PR #30](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/30)） |
| [E07](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0008-E07-IBD-Cadmium-Dependence) | Geant4: 逆ベータ崩壊の陽電子と中性子の時間差と、Cd の量 | マージ済み（[PR #32](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/32)） |
| [E09](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E09-Correlated-Background) | Python: 相関背景と原子炉 ON/OFF の差引き | マージ済み（[PR #30](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/30)） |
| [E10](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E10-Cadmium-Dependence) | Geant4: Cd の量と遅延時間 | マージ済み（[PR #29](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/29)） |
| [E11](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E11-External-Neutron-Shield) | Geant4: 外から入る中性子と水素を含む遮蔽 | マージ済み（[PR #30](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/30)） |
| [E12](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E12-Cosmic-Muon-Veto) | Geant4: 宇宙線ミューオンと 3 槽目の veto | マージ済み（[PR #30](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/30)） |

## Architecture Decision Records (ADR)

- [ADR-0001: Python と Geant4 による段階的な実装・数値実験](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0001-Implementation-and-Experiment-Plan) — Proposed (2026-11-29)

- [ADR-0002: Python 遅延同時計測モデルの設計と事前検証](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0002-Python-Delayed-Coincidence-Model) — Accepted (2026-11-29)

- [ADR-0003: Python と Geant4 の共通データ契約](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0003-Common-Data-Format) — Proposed (2026-11-30)

- [ADR-0004: 開発環境の分離](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0004-Development-Environment) — Proposed（環境調査マージ済み） / [PR #11](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/11)
- [ADR-0005: LT の主題と段階的な構成](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0005-Talk-Goals-and-Scope) — Proposed / マージ済み [PR #12](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/12)

- [ADR-0006: 共通型・設定・乱数系列](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0006-Common-Models-Config-RNG) — Accepted / マージ済み [PR #17](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/17)

- [ADR-0007](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0007-Geant4-Positron-Scope) — Geant4 の必須範囲は E05、正本は [PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26) でマージ済み。

- [ADR-0008: E07 で逆ベータ崩壊の事象を追跡し、Cd の量による時間差の変化を調べる](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0008-E07-IBD-Cadmium-Dependence) — Accepted (2026-12-22) / マージ済み [PR #31](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/31)、[PR #32](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/32)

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
- [M1-06: 模式的なパルス波形](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M1-06-Illustrative-Pulse-Shape) — マージ済み [PR #20](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/20)
- [M2-01: 真偽分類と評価集計](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-01-Truth-Evaluation) — マージ済み [PR #21](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/21)
- [M2-02: 汎用 CLI と共通データ入出力](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-02-Simulation-IO) — [PR #24](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/24)（マージ済み、[e618bbf](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/e618bbfefbba8df5cc33d61c0ffe776a6af98592)）
- [M2-03: E01〜E04 正式数値実験と統計判定](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-03-Formal-Numerical-Experiments) — [PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（マージ済み、[947d4a4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/947d4a41afe642e5a7222cff7f27ad4f9564d8a2)）
- [M2-04: 発表用グラフ F3〜F6](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-04-Presentation-Figures) — [PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（マージ済み、[947d4a4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/947d4a41afe642e5a7222cff7f27ad4f9564d8a2)）

## Development Guide

- 共通開発・AI 支援規約（マージ済み）: [PR #10](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/10)、[AGENTS.md @ 76480ba](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/76480ba891efe2b573ae1ab77494528e9eb683d3/AGENTS.md)
