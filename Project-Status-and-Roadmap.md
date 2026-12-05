# 成果・検証・今後のロードマップ

- 更新日: 2026-12-05（JST）
- 確認版: main [947d4a4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/947d4a41afe642e5a7222cff7f27ad4f9564d8a2)（PR [#22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22) のマージ後）。
- 正本: [実装・数値実験計画](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/implementation_plan.md)、[README](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/README.md)、[発表概要](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/project_overview.md)。
- 直近の成果: M2-03/04 の正式実験と発表図を [PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（マージ済み、[947d4a4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/947d4a41afe642e5a7222cff7f27ad4f9564d8a2)） で反映。
- 索引: [Wiki Home](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/Home)。

## 1. ゴールと現在地

中心の問いは「なぜ時間差を持つ二つの信号が、直接見えない反ニュートリノの検出の手掛かりになるのか？」。
史実の確認、理想化した Python 数値実験、Geant4 による検出器応答の比較を段階的につなぐ。
2027 年 1 月中旬以降の 30 分発表を見込むが、具体日・質疑枠は未確定。
Python 優先版を先に完成させ、余力と検証状況によって Geant4 の比較を追加する。

**main の到達点: Python の生成・観測選別・真値評価・正式数値実験と発表図 F3〜F6 が揃った。**
正式実験の事前判定とレビュー対応後の完全再現を確認済み。
GitHub で確認した open Issue は LT 構成 [#5](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/5) のみで、open PR は0件。
M2-02 の汎用 CLI は未完了。

| マイルストーン | 状態 | 到達点・残作業 |
| --- | --- | --- |
| M0 物理・設計 | 4/5 完了 | モデル・データ契約・環境調査済み、M0-05 構成は中間ベースライン |
| M1 Python 基盤 | 6/6 完了 | 共通型、生成、選別、決定的テスト、模式パルス |
| M2 Python 数値実験 | 3/5 完了 | M2-01・03・04 マージ済み（[#22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)）、M2-02 の汎用 CLI・M2-05 の下書きが残る |
| M3 Geant4 基盤 | 未着手 | M0-04 の環境調査済み、Geant4 本体のビルド・バッチ検証は未実施 |
| M4 検出応答 | 未着手 | 検出・変換・E05〜E07 |
| M5 比較・発表準備 | 未着手 | 検証済み結果の比較、資料完成、再現手順、リハーサル |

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
| M2-03 | [正式数値実験と事前判定](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-03-Formal-Numerical-Experiments)、12 実行・54 選別、集計・不確かさ・再現条件を保存 | [#22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22) |
| M2-04 | [発表用 F3〜F6](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-04-Presentation-Figures)、PNG/SVG の作図・再生成確認 | [#22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22) |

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

標準 `make test` はマージ後の現行 main で2026-12-05に再実行し、**399 件すべて合格**（1.67 s）。
2026-12-05時点の環境は Python 3.12.16、NumPy 2.5.5、Matplotlib 3.11.2、SciPy 1.18.1、pytest 9.2.0（ロック済み）。
各マージ段階で記録された累計テスト件数は以下のとおり。

| 段階 | 全テスト合格数 | 検証根拠 |
| --- | ---: | --- |
| M1-01 | 2 | [環境整備](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/development_environment.md) |
| M1-02/03 | 140 | [生成の検証](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m1_03_generation.md) |
| M1-04/05 | 253 | [選別の検証](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m1_05_selection_tests.md) |
| M1-06 | 301 | [波形の検証](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m1_06_pulse_shape.md) |
| M2-01 | 363 | [評価の検証](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m2_01_evaluation.md) |
| M2-03/04 | 399 | [正式試行・レビュー対応](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m2_03_formal_experiments.md) |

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

再確認するコマンド（環境の準備は [README](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/README.md) に従う）:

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
詳細は [正式実験報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m2_03_formal_experiments.md)、[集計](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/data/results/formal-v1/aggregate.json)、[作図記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m2_04_presentation_figures.md)。
レビュー対応後に全12実行・54選別を独立再実行し、114生CSVのハッシュ、全12集計・ヒストグラム、provenance を除く全メタデータと合算結果の一致を確認した。
初回の来歴は変更していない。

## 5. 次の優先課題

### M2-02: CLI と集計データ出力（次の P0）

[v1 データ契約](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/data_format.md) と [評価 API](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m2_01_evaluation.md) を基に、実装前に入出力の期待値を決める。

- 実行条件、シード、出力先、run ID / selection ID、metadata を保存する CLI。
- 観測・候補・受理ペアと観測区間 ID の対応および CSV/JSON の往復。
- raw/results の参照・件数整合性、分子・分母・単位・null・ヒストグラムの保存、未完了バンドルとの区別。
- 固定した観測・真値を再利用できる窓掃引（窓変更で生成し直さない）。
- 手製 v1 サンプルと決定的なテストによる往復・再現性検証。
- [正式実験の拡張 metadata キーと formal-v1 読み戻し](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/947d4a41afe642e5a7222cff7f27ad4f9564d8a2/docs/m2_03_formal_experiments.md?plain=1#L184) の互換性方針を決める。

上は次のタスクの範囲であり、実装済みとみなさない。
[PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22) の専用ドライバは正式試行の保存に限定し、任意設定・既存バンドル読み戻しの汎用 CLI を完成させるものではない。

### Python 優先版を完成させる工程

| 順序 | 成果物 |
| --- | --- |
| M2-03 | [正式実験・判定](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-03-Formal-Numerical-Experiments) は実行・再現・レビュー・マージ済み（[#22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)） |
| M2-04 | [発表図 F3〜F6](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-04-Presentation-Figures) は作成・検証・レビュー・マージ済み（[#22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)） |
| M2-05 | Python だけで成立する30分 LT の下書き（発表条件・構成 M0-05 の合意が必要） |

M0-05 の具体日・質疑枠・聴衆の前提知識・説明の比重・参加型要素・資料公開/録画・タイトルと構成の承認は [#5](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/5) で継続する。
Geant4 は M3〜M4 で別工程として検証し、M5 で比較と発表準備を行う。
正式数値実験と Python 発表用図はマージ済み。
汎用 M2-02、スライドへの配置、Geant4 比較、会場での表示検証は未実施。
史実の観測結果、設定した合成モデル、数値実験で得た結果は引き続き区別する。
