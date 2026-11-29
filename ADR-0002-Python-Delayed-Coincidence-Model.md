# ADR-0002: Python 遅延同時計測モデルの設計と事前検証

- 日付: 2026-11-29
- ステータス: Accepted（作業方針は承認済み、初回レビューの指摘を反映、設計書の PR は再レビュー待ち）
- 対応タスク: [M0-02 / Issue #2](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/2)
- レビュー対象: [PR #8](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/8) / コミット版 `24b7263`
- 正本（レビュー版）: [ADR-0002](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/24b7263900c726d54a10d9ec0bed110f29382f70/docs/adr/0002-python-delayed-coincidence-model.md)
- 関連する設計: [M0-02 の作業結果](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-02-Python-Delayed-Coincidence-Model)

## 決定の要点

- Python の理想モデルでは一組の triad を対象とし、指数分布の遅延と独立な背景候補を生成する。仮定値と歴史的実測値は区別する。
- 観測ヒットによる決定的な一対一の選別を採用し、真値は評価専用とする。
- E01〜E04 の解析的参照、試行条件、統計的判定基準を結果を見る前に固定する。適格候補対の解析値と一対一制約下の受理数を区別する。
- 作業を設計に限定し、スキーマは M0-03、コードは M1、数値実験は M2 で行う。

承認された 7 ステップ、代替案、設計上のトレードオフの詳細は正本を参照する。現在は PR レビュー中のため、上記コミットの内容に基づく要約であり、マージ済みの main の内容ではない。
