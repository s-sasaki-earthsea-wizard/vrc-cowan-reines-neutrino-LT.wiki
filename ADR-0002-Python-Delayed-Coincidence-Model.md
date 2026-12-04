# ADR-0002: Python 遅延同時計測モデルの設計と事前検証

- 日付: 2026-11-29
- ステータス: Accepted
- 対応タスク: [M0-02 / Issue #2](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/2)
- 正本: [docs/adr/0002-python-delayed-coincidence-model.md (main)](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/8c139134ee6a9f28645152e2f83ac83f49f330dc/docs/adr/0002-python-delayed-coincidence-model.md)
- 反映済み PR: [PR #8](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/8)（マージ時点の版: [c233083](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c233083df51765bb36b229cd093a980d767f23d3/docs/adr/0002-python-delayed-coincidence-model.md)）
- 関連する設計: [M0-02 の作業結果](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-02-Python-Delayed-Coincidence-Model)

## 決定の要点

- Python の理想モデルでは一組の triad を対象とし、指数分布の遅延と独立な背景候補を生成する。
  仮定値と歴史的実測値は区別する。
- 観測ヒットによる決定的な一対一の選別を採用し、真値は評価専用とする。
- E01〜E04 の解析的参照、試行条件、統計的判定基準を結果を見る前に固定する。
  適格候補対の解析値と一対一制約下の受理数を区別する。
- 作業を設計に限定し、スキーマは M0-03、コードは M1、数値実験は M2 で行う。

設計に基づく生成・選別・評価は M1 と M2-01 で実装・検証済み。
事前固定の判定による [M2-03 の正式実験](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-03-Formal-Numerical-Experiments) は [PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（[269382d](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/269382d3f1fd99b41f66571806d01508aaeec3d1)、レビュー中・未マージ） に提出しており、設計の決定自体は変更していない。
承認された 7 ステップ、代替案、設計上のトレードオフの詳細は `main` の正本を参照する。
