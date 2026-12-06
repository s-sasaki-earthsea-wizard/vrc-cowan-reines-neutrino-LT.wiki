# 成果・検証・今後のロードマップ

- 更新日: 2026-12-06（JST）
- 確認版は main [205d049](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/205d0497f005140e3f9c17d0882aee09a6e42b5f) と E05 のレビュー対象 [55b80cd](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/55b80cda5e596511c22f524a2047e2379cc228fe)（[PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26)）。
- 正本: [実装・数値実験計画](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/205d0497f005140e3f9c17d0882aee09a6e42b5f/docs/implementation_plan.md)、[README](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/205d0497f005140e3f9c17d0882aee09a6e42b5f/README.md)、[発表概要](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/project_overview.md)。
- 直近の成果: M2-03/04 の正式実験と発表図を [PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（マージ済み、[947d4a4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/947d4a41afe642e5a7222cff7f27ad4f9564d8a2)） で反映。
- 直近の追加成果: [M2-02: 汎用 CLI と共通データ入出力](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-02-Simulation-IO) を [PR #24](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/24)（マージ済み、[e618bbf](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/e618bbfefbba8df5cc33d61c0ffe776a6af98592)） で反映。
- 索引: [Wiki Home](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/Home)。

## 1. ゴールと現在地

中心の問いは「なぜ時間差を持つ二つの信号が、直接見えない反ニュートリノの検出の手掛かりになるのか？」。
史実の確認、理想化した Python 数値実験、Geant4 による検出器応答の比較を段階的につなぐ。
2027 年 1 月中旬以降の 30 分発表を見込むが、具体日・質疑枠は未確定。
Python 版の下書きは main にあり、標準版で扱う Geant4 の範囲は [ADR-0007](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0007-Geant4-Positron-Scope) を参照。

**main の到達点: Python の生成・観測選別・真値評価・正式数値実験・発表図 F3〜F6・汎用 CLI とデータ読み戻しが揃った。**
正式実験の事前判定とレビュー対応後の完全再現を確認済み。
GitHub で確認した open Issue は LT 構成 [#5](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/5) のみで、M2-02 [#23](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/23) は完了・クローズ済み。
[Python 版スライド下書き](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/205d0497f005140e3f9c17d0882aee09a6e42b5f/slides-jp/index.html) は [PR #25](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/25) でマージ済み。
[E05 陽電子の即発応答](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E05-Positron-Prompt-Response) の検証結果と図 F7 は [PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26) でレビュー中。

| マイルストーン | 状態 | 到達点・残作業 |
| --- | --- | --- |
| M0 物理・設計 | 4/5 完了 | モデル・データ契約・環境調査済み、M0-05 構成は中間ベースライン |
| M1 Python 基盤 | 6/6 完了 | 共通型、生成、選別、決定的テスト、模式パルス |
| M2 Python 数値実験 | 5/5 マージ済み | E01〜E04 と発表下書き（[PR #25](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/25)） |
| M3 Geant4 基盤 | [PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26) でレビュー中 | 11.4.3 の arm64 ビルド、公式 B1、三槽と陽電子線源を検証 |
| M4 検出応答 | E05 はレビュー中 | 付与・収支・観測ヒットへの変換を検証（[E05 陽電子の即発応答](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E05-Positron-Prompt-Response)） |
| M5 比較・発表準備 | 一部レビュー中 | 即発段階の比較と [発表図 F7](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/55b80cda5e596511c22f524a2047e2379cc228fe/slides-jp/assets/images/F7_positron_response.png) を作成、会場確認とリハーサルは未実施 |

## 2. ここまでの成果と根拠

| タスク | 成果 | PR |
| --- | --- | --- |
| M0-01 | [物理と史実](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-01-Cowan-Reines-Physics-and-History)を整理し、1953/1956 年の区別と文献根拠を記録 | [#6](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/6) |
| M0-02 | [数値モデル](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-02-Python-Delayed-Coincidence-Model)の仮定・選別・評価・統計判定を事前設計 | [#8](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/8) |
| M0-03 | [共通データ契約 v1.0.0](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-03-Common-Data-Format)と手製データ例を用意 | [#9](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/9) |
| M0-04 | [開発環境調査](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-04-Development-Environment)と Geant4 環境の見通し | [#11](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/11) |
| M0-05 | [LT の中間構成案](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-05-Talk-Outline)を作成（未決事項あり、Issue [#5](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/5)） | [#12](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/12) |
| 開発規約 | [共通開発規約](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/AGENTS.md)・AI 支援の表示を統一 | [#10](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/10) |
| M1-01 | [ロック済み Python workspace](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/development_environment.md)、Makefile、スモーク検証 | [#14](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/14) |
| M1-02/03 | [共通型・乱数系列](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M1-02-Common-Models-Config-RNG)と [信号・背景生成器](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M1-03-Signal-and-Background-Generation) | [#17](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/17) |
| M1-04/05 | [観測だけの選別器](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M1-04-Coincidence-Selection)と [決定的な単体・結合テスト](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M1-05-Selection-Tests) | [#16](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/16) |
| M1-06 | [表示専用の模式波形](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M1-06-Illustrative-Pulse-Shape)と小規模 PNG 例 | [#20](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/20) |
| M2-01 | [真偽分類・評価・集計](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-01-Truth-Evaluation)、独立計数・分布、計画規模のスモーク | [#21](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/21) |
| M2-02 | [M2-02: 汎用 CLI と共通データ入出力](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-02-Simulation-IO)、521件合格・全正式バンドル読み戻し（マージ済み） | [PR #24](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/24) |
| M2-03 | [正式数値実験と事前判定](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-03-Formal-Numerical-Experiments)、12 実行・54 選別、集計・不確かさ・再現条件を保存 | [#22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22) |
| M2-04 | [発表用 F3〜F6](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-04-Presentation-Figures)、PNG/SVG の作図・再生成確認 | [#22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22) |
| M2-05 | [Python 版スライド下書き](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/205d0497f005140e3f9c17d0882aee09a6e42b5f/slides-jp/index.html) | [PR #25](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/25) |
| M3〜M5 の E05 | [E05 陽電子の即発応答](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E05-Positron-Prompt-Response) と F7（レビュー中） | [PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26) |

## 3. 実装の構成

```text
Generation
  ├─ ObservationDataset → candidates → accepted pairs → evaluation
  │         └─ illustrative waveform (display only)         ↑
  └─ TruthDataset ──────────────────────────────────────────┘
                  (evaluation only, never fed to selection)
```

生成器は観測と評価用の真値を分離する。
選別器は各観測区間のヒットだけから候補化・時間差に基づく一対一ペアリングを行う。
評価器は選別後に真値を照合し、受理率・純度・誤ペア率、誤ペアの排他的4区分、全適格対 X・競合 C、遅延分布を求める。
模式波形は説明用で、選別の入力にはしない。
E01 の truth_only モードでは観測選別を行わず、生成遅延を評価する。

根拠: [選別 API](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m1_04_coincidence.md)、[波形 API](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m1_06_pulse_shape.md)、[評価 API](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m2_01_evaluation.md)。

## 4. 検証実績

標準 `make test` は PR #24 のレビュー対応版で **521 件合格**（9.78 s）。
2026-12-06 にマージ済み main の一時ワークツリーで既存のロック済み環境と当該 worktree の PYTHONPATH を用い、`python -m pytest simulation/pylogic/tests` を実行し、**521 件すべて合格**（13.48 s）。
2026-12-05時点の環境は Python 3.12.16、NumPy 2.5.5、Matplotlib 3.11.2、SciPy 1.18.1、pytest 9.2.0（ロック済み）。
各マージ段階で記録された累計テスト件数は以下のとおり。

| 段階 | 全テスト合格数 | 検証根拠 |
| --- | ---: | --- |
| M1-01 | 2 | [環境整備](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/development_environment.md) |
| M1-02/03 | 140 | [生成の検証](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m1_03_generation.md) |
| M1-04/05 | 253 | [選別の検証](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m1_05_selection_tests.md) |
| M1-06 | 301 | [波形の検証](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m1_06_pulse_shape.md) |
| M2-01 | 363 | [評価の検証](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m2_01_evaluation.md) |
| M2-03/04 | 399 | [正式試行・レビュー対応](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/e618bbfefbba8df5cc33d61c0ffe776a6af98592/docs/m2_03_formal_experiments.md) |
| M2-02 | 521 | [実装・検証記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/e618bbfefbba8df5cc33d61c0ffe776a6af98592/docs/m2_02_simulation_io.md) |

テストは観測・真値の分離、固定シードの再現性、境界、欠測・不完全真値、競合、単位と件数保存、独立参照実装、意図的な変種による検出力を確認している。
M2-01 は単体56件と結合6件を含み、複数寄与の行順の回帰も検出する。
PR #21 の全12レビュースレッドは対応・解決済み。

### 計画規模のスモーク（正式試行ではない）

M2-01 で seed 42、W=4 µs の1窓の計画規模の生成・選別・評価を検証した。
X は窓を満たすすべての適格対、C は端点を共有する適格対の組数、K は実際の一対一受理数である。

| 実験相当 | 区間数 | 候補数 | X | C | K |
| --- | ---: | ---: | ---: | ---: | ---: |
| E02 | 1 | 400,336 | 164 | 1 | 163 |
| E03 | 100,000 | 200,000 | 63,048 | 0 | 63,048 |
| E04 | 1 | 420,454 | 8,189 | 119 | 8,072 |

通常実行・python -O の計数一致、件数保存則、M1-05 の受理数との一致を確認済み。
根拠は [M2-01 検証記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m2_01_evaluation.md)。
これらは合成モデルの動作確認であり、実測の検出率、正式な統計判定、発表用の最終数値を意味しない。

再確認するコマンド（環境の準備は [README](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/205d0497f005140e3f9c17d0882aee09a6e42b5f/README.md) に従う）:

```bash
make test
.venv/bin/python scripts/smoke_evaluation.py
.venv/bin/python scripts/smoke_pulse.py /tmp/pulse-example.png
```

上記 main のスモークと模式例の検証結果は各マージ時の記録に基づく。

### 正式試行・発表図（マージ済み）

[PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（マージ済み、[947d4a4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/947d4a41afe642e5a7222cff7f27ad4f9564d8a2)） では seed 42/43/44 で E01〜E04 の固定条件を実行し、全12実行・54窓別選別を正常終了した。
E01 の Gamma 和・CDF、E02 の全6窓の X 判定、E03 の全6窓の厳密二項予測範囲が事前判定を満たした。
E04 は全窓の件数保存と適格対上限等の決定的整合条件を満たした（純度・効率の理論一致の統計判定は設定していない）。
W=16→32 µs で真の受理率は 95.04→94.03%、純度は 59.52→42.68%、誤ペアは 19,373→37,861 件（3 seed 合計）となった。
軽微7件に対応し、任意2件は後続課題として記録して保留した。
追加36件を含む399テスト合格、旧28件をすり抜けた7変種の検出、F4〜F6 の注記・凡例改善と PNG/SVG 計8ファイルの再生成一致を確認した。
詳細は [正式実験報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/e618bbfefbba8df5cc33d61c0ffe776a6af98592/docs/m2_03_formal_experiments.md)、[集計](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/data/results/formal-v1/aggregate.json)、[作図記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m2_04_presentation_figures.md)。
レビュー対応後に全12実行・54選別を独立再実行し、114生CSVのハッシュ、全12集計・ヒストグラム、provenance を除く全メタデータと合算結果の一致を確認した。
初回の来歴は変更していない。

### E05 陽電子の即発応答（レビュー中）

3 シード合計で 4,935 / 30,000 件の即発候補が成立し、レビュー対応後の Python の回帰試験は 546 件すべて合格した。[検証報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/55b80cda5e596511c22f524a2047e2379cc228fe/docs/e05_positron_response_results.md)

## 5. 次の優先課題

### M2-02: CLI と集計データ出力（マージ済み）

[M2-02: 汎用 CLI と共通データ入出力](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-02-Simulation-IO) を [PR #24](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/24)（マージ済み、[e618bbf](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/e618bbfefbba8df5cc33d61c0ffe776a6af98592)） に実装した。
3コマンドによる生成・再解析・検証と、共通 v1 の保存・読み戻し、真値の不完全性・出力衝突・来歴の検証を行う。
レビュー対応版の標準 make test とマージ後の一時ワークツリーでの pytest は521件合格（レビュー前485＋36）。
独立参照4実行・12選別の再照合、データ検証13変種の検出、正式12実行・54選別の読み戻しを確認した。
正式データ163ファイルの SHA-256 は検証前後で一致。
正本は [実装・検証記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/e618bbfefbba8df5cc33d61c0ffe776a6af98592/docs/m2_02_simulation_io.md)、main の [実装計画](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/205d0497f005140e3f9c17d0882aee09a6e42b5f/docs/implementation_plan.md) を参照。
全10レビュースレッドを解決し、Issue #23 は完了・クローズ済み。

### Python 優先版を完成させる工程

| 順序 | 成果物 |
| --- | --- |
| M2-03 | [正式実験・判定](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-03-Formal-Numerical-Experiments) は実行・再現・レビュー・マージ済み（[#22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)） |
| M2-04 | [発表図 F3〜F6](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-04-Presentation-Figures) は作成・検証・レビュー・マージ済み（[#22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)） |
| M2-05 | 30 分の [Python 版スライド下書き](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/205d0497f005140e3f9c17d0882aee09a6e42b5f/slides-jp/index.html) は [PR #25](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/25) でマージ済み |

M0-05 の具体日・質疑枠・聴衆の前提知識・説明の比重・参加型要素・資料公開/録画・タイトルと構成の承認は [#5](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/5) で継続する。
E05 の次の作業は [PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26) のレビューと、本編への F7 の配置・会場表示の確認。
中性子捕獲 E06 と遅延ペア E07 は任意の後続実験とする。[ADR-0007 の正本](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/55b80cda5e596511c22f524a2047e2379cc228fe/docs/adr/0007-geant4-positron-scope.md)
史実の観測結果、設定した合成モデル、数値実験で得た結果は引き続き区別する。
