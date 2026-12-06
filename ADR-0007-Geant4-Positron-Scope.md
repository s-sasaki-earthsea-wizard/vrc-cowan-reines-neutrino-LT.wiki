# ADR-0007　Geant4 の必須実験を陽電子の即発応答までとする

実験範囲は 2026-12-06 に合意し、正本の変更は [PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26)（[55b80cd](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/55b80cda5e596511c22f524a2047e2379cc228fe)）でレビュー中。[ADR-0007 の正本](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/55b80cda5e596511c22f524a2047e2379cc228fe/docs/adr/0007-geant4-positron-scope.md)

Python 理想モデルでは信号の即発段階で左右に閾値内のヒットが必ず一組生じる。
E05 では標的で生じた陽電子を輸送し、同じ観測条件で即発候補を作れる割合を全生成イベントに対して求める。[事前計画](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/55b80cda5e596511c22f524a2047e2379cc228fe/docs/e05_positron_response_plan.md)
中性子捕獲の E06 と、検証済み E06 を使う遅延ペア比較の E07 は任意の後続実験とする。[ADR-0007 の正本](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/55b80cda5e596511c22f524a2047e2379cc228fe/docs/adr/0007-geant4-positron-scope.md)

E05 の正式試行と図は [E05 陽電子の即発応答](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/E05-Positron-Prompt-Response) にまとめた。
