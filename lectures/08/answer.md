# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
- step1→[判定] 合格：退行ケースはすべて合格しました
- step2→[判定] 不合格：退行ケースのうち 3 件が不合格です。この変更はゲートで止まります
- step3→[判定] 合格：退行ケースはすべて合格しました

- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
- agent.pyから根拠の文章を削除したことにより、「出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格」となっている。出典や根拠の回で×がつき、不合格となった。
- 気づき・疑問：
- 根拠がないことにより、きちんと不合格を返すことができることが確認できた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：予備のモデルで同じゲートを回す
- 結果：
- 1回目→usage: gate.py [-h] [--stage {0,1}] [--repeat REPEAT] [--name NAME] [--wait WAIT] [--no-record] [--save-baseline]
gate.py: error: unrecognized arguments: --name予備モデル
- 2回目→usage: gate.py [-h] [--stage {0,1}] [--repeat REPEAT] [--name NAME] [--wait WAIT] [--no-record] [--save-baseline]
gate.py: error: unrecognized arguments: --name予備モデル
- 3回目→usage: gate.py [-h] [--stage {0,1}] [--repeat REPEAT] [--name NAME] [--wait WAIT] [--no-record] [--save-baseline]
gate.py: error: unrecognized arguments: --name予備モデル
- 気づき・疑問：
- 切換先のモデルとして予備モデルgemini-3.1-flash-liteを設定しても、切換先としては使えないことがわかった。ということは、今利用しているモデルが提供終了となってしまった場合はどうすればいいのか。新しいモデルにサクッと切換ができないのではないかという疑問を持った。
