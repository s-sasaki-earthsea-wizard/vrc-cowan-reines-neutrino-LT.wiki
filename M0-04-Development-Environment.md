# M0-04: 開発・数値実験環境調査

- 状態: 調査マージ済み（[PR #11](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/11)、[Issue #4](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/4)）。
- 正本: [開発環境調査と M1-01 の検証](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/76480ba891efe2b573ae1ab77494528e9eb683d3/docs/development_environment.md)
- [ADR-0004](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0004-Development-Environment)

調査時は Python 3.12.7 と uv の workspace 同期・import、Matplotlib PNG 出力、Node 24.23.0 のスライド HTTP 配信、Ubuntu 24.04 ARM64 コンテナ起動を確認した。
当時は pytest 0 件。

M1-01（[PR #14](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/14)）で mise・ロック済み workspace と Makefile を整備し、Python 3.12.16 / uv 0.9.18、Node 24.23.0 を使用する環境で install、serve、2 件の test を検証した。
現行手順は [README](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/205d0497f005140e3f9c17d0882aee09a6e42b5f/README.md) を参照。

M0-04 の後、Geant4 11.4.3 の Linux arm64 ビルドと B1・E05 のバッチ実行を確認した（[PR #26](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/26) でレビュー中）。[検証報告](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/a5378573dd2c9cba76d1c946056af4871e239ba1/docs/e05_positron_response_results.md)
