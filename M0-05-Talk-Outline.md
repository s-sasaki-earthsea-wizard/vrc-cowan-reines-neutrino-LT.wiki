# M0-05: LT のゴールと全体構成案

- 状態: **議論用・レビュー中**（2026-12-02）。発表時間・時期・実装優先順位は合意済み。構成詳細は議論中・未マージ。
- [PR #12](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/12) / [Issue #5](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/5)
- 正本候補: [発表目標 @ 4f3bdc5](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/4f3bdc53067d6a3dd27dc36a13a2e3aef0cf7270/docs/project_overview.md)、[構成案 @ 4f3bdc5](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/4f3bdc53067d6a3dd27dc36a13a2e3aef0cf7270/docs/talk_outline.md)
- [ADR-0005](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0005-Talk-Goals-and-Scope)

中心の問い: なぜ時間差のある信号が反ニュートリノ検出の手掛かりになるのか。VRChat の慣習に従い 30 分を超えるトークも LT と呼ぶため、本発表も LT と呼称する。発表時間は 30 分予定、開催は 2027 年 1 月中旬以降（具体日は未定）。まず Python の E01〜E04、図と発表下書きを完成させ、余力と検証状況が許せば Geant4 E05〜E07 の比較を本編に追加する。標準版は Geant4 に 6 分を割き、間に合わなければその時間を Python の考察・史実などへ振り替え、同じ 30 分の代替構成とする。歴史的背景と対照測定、反応・検出器・模式時系列、E01〜E04 の原理検証を結びつける。発表に使う数値実験の結果は未生成。歴史的根拠は [M0-01 の正本](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/main/docs/physics_notes.md)。

標準版・Python 優先版ともに質疑込みの 25 分／20 分本編への圧縮案を用意した。E04 の時間窓トレードオフ、史実の対照測定と結論は残す。図表 ID と制作タスクの対応は正本候補の構成案を参照。PR #12 はレビュー中の提案として開いたままにし、構成の承認後に Issue #5 の完了条件を確認する。
