# ADR-0007　Geant4 の必須実験を陽電子の即発応答までとする

実験範囲は 2026-12-06 に合意し、正本の変更は [PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26)（[1601555](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/160155515d5718432a7ee0ee60ca63aa96b9e5a0)）でマージ済み。[ADR-0007 の正本](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/docs/adr/0007-geant4-positron-scope.md)

Python 理想モデルでは信号の即発段階で左右に閾値内のヒットが必ず一組生じる。
E05 では標的で生じた陽電子を輸送し、同じ観測条件で即発候補を作れる割合を全生成イベントに対して求める。[事前計画](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/160155515d5718432a7ee0ee60ca63aa96b9e5a0/docs/e05_positron_response_plan.md)
中性子捕獲の E06 と遅延ペア比較の E07 は追加実験に位置付ける。[ADR-0007 の正本](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c700b55cc9aa0e3606c2247010a6f4eaf2cca877/docs/adr/0007-geant4-positron-scope.md)

E05 の正式試行と図は [E05 陽電子の即発応答](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E05-Positron-Prompt-Response) にまとめた。

## 2026-12-14 の進捗

E06 の着手を決め、正式 3 シードで検証した実装と集計を [PR #27](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/27) でマージした。[E06 の検証概要](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E06-Neutron-Capture-Response)
発表の標準版は E05 までで成立させ、E06 の補足はスライド準備で発表尺に合わせて採否を判断する。[発表までの残タスク](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/Project-Status-and-Roadmap#5-発表までの残タスク)
