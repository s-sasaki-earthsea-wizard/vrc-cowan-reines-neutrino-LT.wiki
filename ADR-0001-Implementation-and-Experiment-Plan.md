# ADR-0001: Python と Geant4 による段階的な実装・数値実験

- 日付: 2026-11-29
- ステータス: Proposed
- 正本: [docs/adr/0001-implementation-and-experiment-plan.md](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/8c139134ee6a9f28645152e2f83ac83f49f330dc/docs/adr/0001-implementation-and-experiment-plan.md)
- 関連資料: [実装・数値実験計画](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/e618bbfefbba8df5cc33d61c0ffe776a6af98592/docs/implementation_plan.md)

## 背景と方針

VRChat 物理学集会 LT で、遅延同時計測の原理と限界を説明するため、Python による理想化モデルを先に完成させ、その後 Geant4 による検出器応答を同じ選別処理で比較する案を採る。
歴史的装置を完全再現することや絶対検出率の再現は標準版の条件としない。

Python のみ、Geant4 を先行する案、詳細な光学応答を初期から扱う案を比較した結果、段階的な実装によって発表に必要な結果を早期に確保し、検出器応答の影響も比較できる方針を優先した。
共通データ形式と変換処理は設計時に決める。

## 実装順序

M0（設計）→ M1（Python 基盤）→ M2（Python 数値実験・最小発表版）→ M3（Geant4 基盤）→ M4（検出応答実験）→ M5（比較・発表準備）。
M3 の環境調査は早めに開始する。

現在は M1 の全タスクと M2-01〜04 が完了している。
[M2-02: 汎用 CLI と共通データ入出力](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-02-Simulation-IO) は実装・検証済み（[PR #24](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/24)（マージ済み、[e618bbf](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/e618bbfefbba8df5cc33d61c0ffe776a6af98592)））、M2-05 の LT 下書きは [PR #25](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/25) が open（main 未反映）。
最新の進捗は [成果・ロードマップ](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/Project-Status-and-Roadmap) を参照する。

## 参照

決定の理由、代替案、トレードオフ、優先順位、数値実験の詳細は上記の ADR 正本と計画書を参照する。
物理的根拠は [M0-01 の調査結果](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-01-Cowan-Reines-Physics-and-History) に整理している。
