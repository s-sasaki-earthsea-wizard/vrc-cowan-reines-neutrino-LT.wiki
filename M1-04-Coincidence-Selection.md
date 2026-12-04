# M1-04: 観測候補の形成と遅延同時計測

- 状態: 実装・レビュー済み（[PR #16](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/16)、main）
- 正本: [実装と API](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/76480ba891efe2b573ae1ab77494528e9eb683d3/docs/m1_04_coincidence.md)

観測区間ごとに同一 triad・同時刻の両槽ヒットを候補化し、エネルギー分類と時間窓の規則で一対一ペアを形成する。
真値は選別器に渡さず、区間の対応は呼び出し側で保持する。
真偽評価は [M2-01](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-01-Truth-Evaluation) で実装・検証済み。
