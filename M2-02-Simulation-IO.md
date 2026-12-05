# M2-02: 汎用 CLI と共通データ入出力

- 状態: **実装・検証済み、レビュー中（main 未反映）**。
- 対応: [Issue #23](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/23)、[PR #24](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/24)（レビュー中、[254bacc](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/254bacce8cf7718066ed78eb76310b2f383a4b18)）。
- 正本のレビュー対象: [実装・検証記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/254bacce8cf7718066ed78eb76310b2f383a4b18/docs/m2_02_simulation_io.md)、[共通データ契約の追記案](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/254bacce8cf7718066ed78eb76310b2f383a4b18/docs/data_format.md)。
- 実装: [CLI](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/254bacce8cf7718066ed78eb76310b2f383a4b18/scripts/run_coincidence_sim.py)、[bundle I/O](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/254bacce8cf7718066ed78eb76310b2f383a4b18/simulation/pylogic/src/cowan_reines/bundle_io.py)、[小規模設定例](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/254bacce8cf7718066ed78eb76310b2f383a4b18/docs/examples/m2_02_small.json)。

## 成果

- generate / analyze / validate の3コマンドで設定・seed・run ID・出力先を指定し、生成、保存観測の再選別、全バンドルの決定的検証を行う。
- v1.0.0 の精密な CSV/JSON 往復と区間・主外部キー・件数・計数/指標/分布の照合を行う。
- 真値なし/不完全でも観測選別を保持し、真値依存の値は null とする。
- 同一観測で時間窓を変更し、元の実行は上書きしない。
- 旧 JSON 拡張は保持し、raw ハッシュを検証する。
- 原来歴と新解析の来歴を区別する。

## 検証（2026-12-05 JST）

| 検証 | 実績 |
| --- | --- |
| make test | **485件合格**（399既存＋86追加、コミット後7.34 s） |
| 手製 v1 サンプル | 真受理1・誤受理1・未検出2、受理率1/3、純度1/2 |
| 小規模 CLI | 3観測モード、E01〜E04相当の4実行の再現性、生成・再解析・検証 |
| 独立参照 | 小規模4実行・12選別の全探索照合に合格 |
| テスト検出力 | 個別9変種すべて検出 |
| 既存正式データ | **全12実行・54選別の読み戻しに合格**、114 raw CSV を含む163ファイルの SHA-256 が検証前後で一致 |

Python 3.12.16 / NumPy 2.5.5 / pytest 9.2.0、依存追加なし。
詳細な条件・手順・未検証事項は [実装・検証記録](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/254bacce8cf7718066ed78eb76310b2f383a4b18/docs/m2_02_simulation_io.md) に記録した。
正式実験を再生成・再判定せず、Geant4 ネイティブ変換、スライド、会場検証は対象外。
実際の別ボリュームマウントや強制停止時の復旧は検証していない。

全体の進捗は [成果・ロードマップ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/Project-Status-and-Roadmap) を参照。
