# M1-03: 信号・背景生成器

- 状態: 実装・レビュー済み（[PR #17](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/17)、main）
- 正本: [生成器の実装と検証](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/76480ba891efe2b573ae1ab77494528e9eb683d3/docs/m1_03_generation.md)

truth_only、連続観測、独立観測の生成 API を実装した。
観測端で欠測した信号も真値台帳に残し、選別器には観測だけを渡す。
seed 42 の計画規模の生成スモークを確認済みだが、正式な三シードの統計試行ではない。
