# ADR-0004: Python・スライド・Geant4 の実行環境を分離する

- 状態: Proposed（環境調査はマージ済み）。
- [PR #11](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/11) / [Issue #4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/4)
- 正本: [ADR-0004](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/76480ba891efe2b573ae1ab77494528e9eb683d3/docs/adr/0004-development-environment.md)

Python と Node はホスト側で管理し、Geant4 は Linux ARM64 の headless コンテナを第一候補とする。
Python 開発を Geant4 ビルドで止めない。
調査・M1-01 の検証は [M0-04](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-04-Development-Environment) と正本を参照。
採用 Geant4 版の正式固定は M3-01。
