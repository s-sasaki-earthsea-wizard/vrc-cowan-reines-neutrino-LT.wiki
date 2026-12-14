# M0-05: LT のゴールと全体構成案

- 状態: **中間ベースライン・議論中**（2026-12-02）。
  発表は 30 分を基準とし、具体日と質疑枠は未確定。
  中間ベースラインとして main にマージ済み（`1d6edfa`）。
  構成詳細は Issue #5 で議論を継続する。
- [PR #12](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/12) / [Issue #5](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/5)
- 正本: [発表目標](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/8c139134ee6a9f28645152e2f83ac83f49f330dc/docs/project_overview.md)、[構成案](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/docs/talk_outline.md)
- [ADR-0005](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0005-Talk-Goals-and-Scope)

中心の問い: なぜ時間差のある信号が反ニュートリノ検出の手掛かりになるのか。
VRChat の慣習に従い 30 分を超えるトークも LT と呼ぶため、本発表も LT と呼称する。
発表時間は 30 分予定、開催は 2027 年 1 月中旬以降（具体日は未定）。
合意した標準版の Geant4 必須範囲は E05 までで、E06・E07 は後続の任意実験とする（[PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26) でマージ済み）。[ADR-0007 の正本](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/docs/adr/0007-geant4-positron-scope.md)
標準版の Geant4 枠は 6 分を目安とし、検証済みの E05 で組む。[標準版の時間配分](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/docs/talk_outline.md)
E06 は正式 3 シードを検証し、実装と集計を [PR #27](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/27) でマージした。[E06 の検証概要](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E06-Neutron-Capture-Response)
持ち時間に応じて、E06 の補足を本編または付録に入れるか判断する。
Python 優先版では同じ枠を Python の考察・史実などに配分する。
歴史的背景と対照測定、反応・検出器・模式時系列、E01〜E04 の原理検証を結びつける。
Python の E01〜E04 と [Python 版スライド下書き](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/205d0497f005140e3f9c17d0882aee09a6e42b5f/slides-jp/index.html) はマージ済み、[E05 陽電子の即発応答](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E05-Positron-Prompt-Response) はマージ済み。
Python の生成・選別・評価の基盤は実装・検証済み（[現在の到達点](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/Project-Status-and-Roadmap)）。
歴史的根拠は [M0-01 の正本](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/8c139134ee6a9f28645152e2f83ac83f49f330dc/docs/physics_notes.md)。

標準版・Python 優先版ともに質疑込みの 25 分／20 分本編への圧縮案を用意した。
E04 の時間窓トレードオフ、史実の対照測定と結論は残す。
図表 ID と制作タスクの対応は正本の構成案を参照。
PR #12 はマージ済み。
構成の承認と完了条件の確認は Issue #5 で継続する。
標準版の作業版と直近の確認項目はロードマップから参照する。[発表までの残タスク](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/Project-Status-and-Roadmap#5-発表までの残タスク)
