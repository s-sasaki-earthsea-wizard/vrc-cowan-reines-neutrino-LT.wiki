# ADR-0004: Python・スライド・Geant4 の実行環境を分離する

- 状態: **Proposed・レビュー中**（2026-12-02）。未マージ。
- [PR #11](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/11) / [Issue #4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/4)
- 正本候補: [docs/adr/0004-development-environment.md @ 0d133e5](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0d133e5cd8335d0ea962b17019ff7c0990b9e052/docs/adr/0004-development-environment.md)

Python の workspace とスライド用 Node はホスト側で管理し、Geant4 は Linux ARM64 の headless コンテナを第一候補とする。Python 開発を Geant4 ビルドで止めない。調査の実績・未検証事項は [M0-04](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-04-Development-Environment) と正本候補を参照。採用 Geant4 版の正式固定は M3-01。
