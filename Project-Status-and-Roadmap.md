# 成果・検証・今後のロードマップ

- 更新日: 2026-12-22（JST）
- 確認版は E07 の [PR #32](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/32) を取り込んだ [main 0e96f80](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/0e96f807db80d2acc33b897bd55438b2030ad815)。
- 正本: [実装・数値実験計画](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0e96f807db80d2acc33b897bd55438b2030ad815/docs/implementation_plan.md)、[README](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0e96f807db80d2acc33b897bd55438b2030ad815/README.md)、[発表概要](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0e96f807db80d2acc33b897bd55438b2030ad815/docs/project_overview.md)。
- 直近の成果: M2-03/04 の正式実験と発表図を [PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（マージ済み、[947d4a4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/947d4a41afe642e5a7222cff7f27ad4f9564d8a2)） で反映。
- 直近の追加成果: [M2-02: 汎用 CLI と共通データ入出力](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-02-Simulation-IO) を [PR #24](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/24)（マージ済み、[e618bbf](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/e618bbfefbba8df5cc33d61c0ffe776a6af98592)） で反映。
- 索引: [Wiki Home](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/Home)。

## 1. ゴールと現在地

中心の問いは「なぜ時間差を持つ二つの信号が、直接見えない反ニュートリノの検出の手掛かりになるのか？」。
史実の確認、理想化した Python 数値実験、Geant4 による検出器応答の比較を段階的につなぐ。
2027 年 1 月中旬以降の 30 分発表を見込むが、具体日・質疑枠は未確定。
Python 版の下書きは main にあり、標準版で扱う Geant4 の範囲は [ADR-0007](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0007-Geant4-Positron-Scope) を参照。

**標準版で使う Python の E01〜E04 と Geant4 の E05 が揃い、発表図 F3〜F7 を作成した。**
正式実験の事前判定とレビュー対応後の完全再現を確認済み。
12 月 22 日時点で公開リポジトリの open PR は 0 件、open Issue は LT 構成 [#5](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/5) と、Geant4 の標的の質量比の範囲の検査 [#34](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/34) の 2 件。
[Python 版スライド下書き](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/205d0497f005140e3f9c17d0882aee09a6e42b5f/slides-jp/index.html) は [PR #25](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/25) でマージ済み。
[E05 陽電子の即発応答](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E05-Positron-Prompt-Response) の検証結果と図 F7 は [PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26) でマージ済み。
標準版の作業ブランチでは、ニュートリノの先史と 1953 年・1956 年の検出器の模式図を追加した。[標準版スライドの作業版](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c611fe9114d12cc189501ba5b108ec95e36d8d4c/slides-jp/index.html)
E06 は正式 3 シードを検証し、実装・集計・再現手順を [PR #27](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/27) でマージした。[E06 の検証概要](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E06-Neutron-Capture-Response)
[E10 Cd の量と遅延時間](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E10-Cadmium-Dependence) と、E05・E10 を本編に入れたスライド初稿（本編 31 枚・付録 13 枚）は [PR #29](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/29) でマージした。
遅延同時計測だけでは除けない背景の対照として、[E09](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E09-Correlated-Background)・[E11](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E11-External-Neutron-Shield)・[E12](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E12-Cosmic-Muon-Veto) を検証し、[PR #30](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/30) でマージした。
発表とは切り離した追加実験として、逆ベータ崩壊の陽電子と中性子を同じイベントで追跡する E07 を [PR #31](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/31) と [PR #32](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/32) でマージした。[ADR-0008 と結果の要約](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0008-E07-IBD-Cadmium-Dependence)

| マイルストーン | 状態 | 到達点・残作業 |
| --- | --- | --- |
| M0 物理・設計 | 4/5 完了 | モデル・データ契約・環境調査済み、M0-05 構成は中間ベースライン |
| M1 Python 基盤 | 6/6 完了 | 共通型、生成、選別、決定的テスト、模式パルス |
| M2 Python 数値実験 | 5/5 マージ済み | E01〜E04 と発表下書き（[PR #25](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/25)） |
| M3 Geant4 基盤 | [PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26) でマージ済み | 11.4.3 の arm64 ビルド、公式 B1、三槽と陽電子線源を検証 |
| M4 検出応答 | E05・E06・E07・E10・E11・E12 マージ済み | [E05 の即発応答](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E05-Positron-Prompt-Response)、[E06 の捕獲と槽への付与](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E06-Neutron-Capture-Response)、[E07 の Cd の量と時間差](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0008-E07-IBD-Cadmium-Dependence)（[PR #32](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/32)）、[E10 の Cd の量](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E10-Cadmium-Dependence)、[E11 の遮蔽](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E11-External-Neutron-Shield)・[E12 の veto](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E12-Cosmic-Muon-Veto)（[PR #30](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/30)） |
| M5 比較・発表準備 | M5-01・02 完了、スライド初稿マージ済み | 即発段階の比較と [発表図 F7](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/slides-jp/assets/images/F7_positron_response.png) を作成、E05・E10 を入れた初稿は [PR #29](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/29)。尺の調整・初期環境での通し再現・会場リハーサルが残る |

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
| M3〜M5 の E05 | [E05 陽電子の即発応答](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E05-Positron-Prompt-Response) と F7（マージ済み） | [PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26) |
| E06 | [E06 中性子の捕獲と遅延応答](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E06-Neutron-Capture-Response)（マージ済み） | [PR #27](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/27) |
| E06 の図 | 捕獲時刻と槽への付与の図 F7b（マージ済み） | [PR #28](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/28) |
| E10・スライド初稿 | [E10 Cd の量と遅延時間](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E10-Cadmium-Dependence)、本編 31 枚・付録 13 枚の初稿（マージ済み） | [PR #29](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/29) |
| E09・E11・E12 | [相関背景と ON/OFF](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E09-Correlated-Background)、[外から入る中性子と遮蔽](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E11-External-Neutron-Shield)、[宇宙線ミューオンと veto](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E12-Cosmic-Muon-Veto)、E06 の同位体の確認（マージ済み） | [PR #30](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/30) |
| E07 | [逆ベータ崩壊の追跡と Cd の量](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0008-E07-IBD-Cadmium-Dependence)、Cd-113 と材料の効果を分ける追加の計算（マージ済み） | [PR #31](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/31)、[PR #32](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/32) |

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

12 月 7 日に [main 1601555](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/160155515d5718432a7ee0ee60ca63aa96b9e5a0) で `make test` を実行して 546 件すべてが合格し、保存済みの E05 正式 3 シードも `verify` で検証できた。
今回の確認には Geant4 の再ビルドと輸送の再実行を含めていない。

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
| E05 | 546 | [E05 の検証報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/docs/e05_positron_response_results.md) |
| E10・スライド初稿 | 561 | [PR #29](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/29) |
| E09・E11・E12 | 597 | [PR #30](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/30)（head [50480d1](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/50480d19320babbc0276988cdbc96580b0301fe6) で `make test`。マージ後の main とツリーが同一） |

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

再確認するコマンド（環境の準備は [README](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/README.md) に従う）:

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

### E05 陽電子の即発応答（マージ済み）

3 シード合計で 4,935 / 30,000 件の即発候補が成立し、レビュー対応後の Python の回帰試験は 546 件すべて合格した。[検証報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/docs/e05_positron_response_results.md)

### E06 中性子の捕獲と遅延応答（マージ済み）

正式 3 シード・30,000 件で中性子の捕獲と捕獲ガンマ線由来の付与を集計し、独立計数と照合した。[条件・結果・検証の要約](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E06-Neutron-Capture-Response)
Geant4 の実装、正式集計、再現手順は main から参照できる。[検証報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/docs/e06_neutron_response_results.md)・[合算データ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/data/results/e06-v1/aggregate.json)・[再現手順](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/simulation/README.md#e06-を再現する)

### E10 Cd の量と遅延時間（マージ済み）

標的の Cd の量だけを 4 水準に変え、各 30,000 件で遅延の数と時刻を比べた。
Cd なしでは遅延の条件を満たしたのは 0.05% だけで、Cd/H = 0.010 では 34.14%、時刻の中央値は 2.75 µs だった。
遅延の割合は Cd/H = 0.0025 と 0.010 で頭打ちになり、事前の予想（単調に増える）とは違った。[条件・結果・検証の要約](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E10-Cadmium-Dependence)・[検証報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/6d1346ddaa73779be5e1a5e3c900d655cfc2c222/docs/e10_cadmium_dependence_results.md)

### E09・E11・E12 背景の対照（マージ済み）

遅延同時計測だけでは除けない背景を一つずつ足し、どの対照で除けるかを調べた。
どれも事前の予想と判定を正式試行の前にコミットし、外れたものは外れたまま記録した。

| 実験 | 主な結果 | 事前の判定・予想で外れたもの |
| --- | --- | --- |
| [E09](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E09-Correlated-Background) | 純度は上限 r_s/(r_s + r_c) を超えない。ON − OFF で炉と無関係な相関背景は消え、炉に連動するものは残る | 判定 b2・b3（W = 16、32 µs）。偶発の見積もりが 5〜15% 過大 |
| [E11](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E11-External-Neutron-Shield) | 遅延型の候補は遮蔽なし 2.98%、500 mm で 0.123%、1,016 mm で 0 件 | 遮蔽なしの割合（予想 5〜15%） |
| [E12](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E12-Cosmic-Muon-Veto) | 同時 49.9%、veto はその約半分を除く。エネルギーの条件を通って残るのは 4/30,000 | 残る仕組み（予想: 中性子の捕獲、結果: かすめたミューオン） |

既定の E05・E06・E10 の出力は新しいイメージでバイト単位で一致し、各集計は SQLite の数え直しと一致した。
E06 の同位体ごとの登録をやめた確認も同じ PR に含む。[E06 の確認](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E06-Neutron-Capture-Response#同位体ごとの登録をやめた確認)

### E07 逆ベータ崩壊と Cd の量（マージ済み）

逆ベータ崩壊の陽電子と中性子を同じイベントで追跡し、標的の Cd/H を 0、0.005、0.010 に変えて、各 100,117 事象の時間差と対の数を比べた。
Cd/H を 0.005 から 0.010 にすると、0.75〜7 µs の時間差の平均は 3.02 µs から 2.68 µs に短くなり、Cd なしでは原子炉に伴う対は偶発と区別できなかった。
対の数は 0.75〜7 µs で 1.014 ± 0.023 倍とほとんど変わらず、事前の判定 4 つのうち 3 つが不合格だった。
追加の計算で、Cd-113 による増加（約 1.14 倍）と、それ以外の材料による減少（約 0.89 倍）が打ち消し合ったと分かった。[ADR-0008 と結果の要約](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0008-E07-IBD-Cadmium-Dependence)・[検証報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0e96f807db80d2acc33b897bd55438b2030ad815/docs/e07_ibd_cadmium_results.md)・[追加の計算の結果](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0e96f807db80d2acc33b897bd55438b2030ad815/docs/e07_cd113_substitution_results.md)

### M2-02 の CLI と集計データ出力

[M2-02: 汎用 CLI と共通データ入出力](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-02-Simulation-IO) を [PR #24](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/24)（マージ済み、[e618bbf](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/e618bbfefbba8df5cc33d61c0ffe776a6af98592)） に実装した。
3コマンドによる生成・再解析・検証と、共通 v1 の保存・読み戻し、真値の不完全性・出力衝突・来歴の検証を行う。
レビュー対応版の標準 make test とマージ後の一時ワークツリーでの pytest は521件合格（レビュー前485＋36）。
独立参照4実行・12選別の再照合、データ検証13変種の検出、正式12実行・54選別の読み戻しを確認した。
正式データ163ファイルの SHA-256 は検証前後で一致。
正本は [実装・検証記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/e618bbfefbba8df5cc33d61c0ffe776a6af98592/docs/m2_02_simulation_io.md)、main の [実装計画](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/docs/implementation_plan.md) を参照。
全10レビュースレッドを解決し、Issue #23 は完了・クローズ済み。

## 5. 発表までの残タスク

### 発表成立に必要な作業

- [ ] **M0-05 発表条件を確定する。**
  開催日、質疑を含む持ち時間、聴衆の前提、会場の表示・公開条件を確認し、本編の尺を決める。[Issue #5](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/5)・[標準版の時間配分](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/docs/talk_outline.md)
- [ ] **M5-03 標準版スライドに E05 を入れ、時間配分を組み直す。**
  現在の作業版を起点に、図 F7、全生成に対する即発候補の成立割合、モデル条件を本編に入れ、導入・結論・発表者ノートの Geant4 の記述も揃える。[標準版スライドの作業版](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c611fe9114d12cc189501ba5b108ec95e36d8d4c/slides-jp/index.html)・[図 F7](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/slides-jp/assets/images/F7_positron_response.png)
  E05 と E10 を本編に入れた初稿は [PR #29](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/29) でマージした。PR #29 の時点で、割り当てた時間は 24 分で、12 枚はまだ時間が決まっていない。
- [ ] **M5-03 史実の出典を確認する。**
  現在の作業版に残る 1956 年の対照測定の具体的方法を一次報告 R2・R3 で確認し、該当ページを発表者ノートに残す。[作業版の確認箇所](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c611fe9114d12cc189501ba5b108ec95e36d8d4c/slides-jp/index.html#L1209)
- [ ] **M5-04 初期状態から発表図を再現する。**
  新しいチェックアウトで手順に沿って F3〜F7 を再生成し、採用した図の版、設定、実行結果を記録する。[再現手順](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/simulation/README.md)
- [ ] **M5-05 最終週に通しリハーサルと表示確認を行う。**
  確定した尺で計時し、ブラウザ・PDF・VRChat 会場で数式、軸、凡例、文字、出典の視認性を確認する。
  会場のネットワーク条件に合わせ、数式と図を表示できる方法を確定する。[実装計画](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/docs/implementation_plan.md)・[Python 版の表示検証](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/25)

### 発表に加える場合の作業

- [x] **E06 の実装・正式集計・再現手順を公開する。**
  [PR #27](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/27) を main にマージした。[検証報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/docs/e06_neutron_response_results.md)・[合算データ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/data/results/e06-v1/aggregate.json)
- [ ] **E06 の本編・付録・見送りを決める。**
  発表準備の第3週末を目安に、検証結果と時間配分を見て約1分の補足を本編に入れるか判断する。
  採用する場合は、公開済みの集計から発表用の図を仕上げ、会場での表示を確認する。
  本編の時間が足りなければ付録に回し、標準版は E05 までで仕上げる。[発表範囲の方針](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0007-Geant4-Positron-Scope)

- [ ] **E09・E11・E12 の採否と配置を決める。**
  [PR #30](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/30) でマージした 5 点の図を、本編・付録・動画のどこで使うかを決める。図はまだスライドに配置していない。[作図記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/fcd2f62df379227162f761017493f21515a21d76/docs/m2_04_presentation_figures.md)

### 発表後の候補

E07 は発表の準備と切り離して先に実施した。スライドには入れていない。[ADR-0008](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0008-E07-IBD-Cadmium-Dependence)
E07 の続きでは、標的の密度と組成（Cd・Cl）の効果を分ける計算と、Geant4 の標的の質量比の範囲の検査（[#34](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/34)）を候補とする。
E09 の偶発の見積もりの改善（相関の時間より十分遅らせた窓で偶発を数える方法など）と、Geant4 11.5 で天然組成のまま E06 を実行する確認も候補とする。
