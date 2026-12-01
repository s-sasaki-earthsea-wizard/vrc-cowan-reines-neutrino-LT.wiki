# M0-04: 開発・数値実験環境調査

- 状態: **レビュー中**（2026-12-02）。未マージ。
- [PR #11](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/11) / [Issue #4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/4)
- 正本候補: [docs/development_environment.md @ 0d133e5](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/0d133e5cd8335d0ea962b17019ff7c0990b9e052/docs/development_environment.md)
- [ADR-0004](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0004-Development-Environment)

検証済み: Python 3.12.7 と uv 全 workspace 同期・import、Matplotlib PNG 出力、Node 24.23.0 のスライド HTTP 配信、Ubuntu 24.04 の ARM64 コンテナ起動。デフォルトの uv sync と Node 26 には課題があり、pytest は 0 件。

Geant4 11.4.3 の構築とデータセットに関する調査のみ実施。実ビルド・バッチ実行は未実施で M3-01/02 へ引き継ぐ。根拠は [公式配布ページ](https://geant4.web.cern.ch/download/)、[公式インストールガイド](https://geant4.web.cern.ch/documentation/dev/ig_html/InstallationGuide/installguide.html) および正本候補の参照先を参照。
