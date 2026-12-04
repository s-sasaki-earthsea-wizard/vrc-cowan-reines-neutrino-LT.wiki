# M0-02: Python 遅延同時計測モデルと事前検証条件

- 策定日: 2026-11-29
- 対応タスク: [M0-02 / Issue #2](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/issues/2)
- 状態: 設計完了・main 反映済み（M1 と M2-01 の実装・検証も完了、正式試行は [PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（[269382d](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/269382d3f1fd99b41f66571806d01508aaeec3d1)、レビュー中・未マージ））
- 正本: [docs/python_coincidence_model.md (main)](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/8c139134ee6a9f28645152e2f83ac83f49f330dc/docs/python_coincidence_model.md)
- 反映済み PR: [PR #8](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/8)（マージ時点の版: [c233083](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/c233083df51765bb36b229cd093a980d767f23d3/docs/python_coincidence_model.md)）
- 判断記録: [ADR-0002](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/ADR-0002-Python-Delayed-Coincidence-Model)
- 物理的根拠: [M0-01 物理と史実（main）](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/8c139134ee6a9f28645152e2f83ac83f49f330dc/docs/physics_notes.md)

## 承認済みプランの作業結果

| Step | 状態 | 結果と正本の参照箇所 |
| --- | --- | --- |
| 1. 生成モデル | 設計済み | 指数分布の平均遅延 4 µs、合成エネルギー分布、独立背景候補のポアソン過程、単位と観測端を定義（§2–3） |
| 2. 選別規則 | 設計済み | 二槽の観測候補を形成し、時間差 0 < Δt ≤ W、時刻順・非再利用でペアを選ぶ（§4） |
| 3. 評価指標 | 設計済み | 真のペア受理率、純度、誤ペア区分、遅延分布、ゼロ分母と欠測の扱いを規定（§5） |
| 4. 解析式 | 設計済み | 指数分布の時間窓受理率、背景の有限観測端補正、全適格対の期待値・分散、競合による受理数の限界を整理（§6） |
| 5. 検証条件 | 設計済み | 6 窓・独立 3 シード、E01〜E04 の試行条件、統計的許容差と小標本時の判定を固定（§7–8） |
| 6. 整合性確認 | 完了 | 解析式の参照数表を乱数なしで再計算し、Markdown の表・リンク・空白などを検査。未決事項を後続タスクへ分離（§1、§9） |
| 7. PR レビュー | 完了（マージ済み） | [PR #8](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/8) で正本の変更をレビュー・マージ |

## レビュー対応

初回レビューで解析式・数値表の独立検算に問題は指摘されなかった。
コメント 9 件への対応として、同時刻の候補形成・ID 順序・エネルギー境界、誤ペア区分、ヒストグラム境界、解析式の対称性の説明、統計判定の詳細を明確化した。
GitHub Markdown API で数式 131 個と表 10 個の変換を検査済み。
ブラウザ上の実描画の目視確認は未実施である。
詳細は反映済み PR と `main` の正本を参照する。

## 設計結果の読み方

E01 は生成遅延、E02 は独立背景の偶発対数、E03 は競合を除いた信号の時間窓受理率、E04 は信号・背景が混在する場合のトレードオフを対象とする。
E02 の低占有率近似を混在時の一対一選別の厳密な期待値とみなさない。

設定値は教育用の仮定であり、1956 年の実装置の計数率や分布の再現ではない。
史実の値・条件・出典は [M0-01 の正本](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/8c139134ee6a9f28645152e2f83ac83f49f330dc/docs/physics_notes.md)、モデルの仮定と適用限界は [M0-02 の正本](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/blob/8c139134ee6a9f28645152e2f83ac83f49f330dc/docs/python_coincidence_model.md) を参照する。

## 後続タスク

[M0-03](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M0-03-Common-Data-Format) のデータ契約に沿い、M1 で生成・選別・表示用波形を実装し、[M2-01](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-01-Truth-Evaluation) で評価・計数・分布を実装した。
main は小規模結合と計画規模スモークまで検証済み。
事前条件を変更せずに実施した [M2-03 の正式試行・統計判定](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/wiki/M2-03-Formal-Numerical-Experiments) は [PR #22](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/pull/22)（[269382d](https://github.com/s-sasaki-earthsea-wizard/vrc-cowan-reines-neutrino-LT/commit/269382d3f1fd99b41f66571806d01508aaeec3d1)、レビュー中・未マージ） に記録した。
設計上の判定条件とシミュレーションの実測結果は区別する。
