# baby-watcher

[![test](https://github.com/Haradasn/baby-watcher/actions/workflows/test.yml/badge.svg)](https://github.com/Haradasn/baby-watcher/actions/workflows/test.yml)

赤ちゃんに語りかける、据え置き型の見守りロボットです。カメラで動きに気づくとそちらを向き、AIが状況に合った言葉を考えて、表情と声で話しかけます。スマホにも通知します。

> 個人の試作（PoC）です。赤ちゃんの安全確認の代わりにはなりません。

![Raspberry Pi 5に冷却ファン、アンプ、スピーカー、カメラのケーブルをつないだ様子](images/desk_setup.jpg)

## しくみ

```mermaid
graph LR
  A[カメラ] --> B[動き検知・顔検出<br>Pi の中で処理]
  B -->|動いた方を向く| F[首振り<br>PCA9685 + SG90]
  B -->|動いた時だけ| C[Claude API<br>画像を読む]
  C --> D[表情<br>GC9A01]
  C --> E[音声<br>Piper TTS]
  C --> G[スマホ通知<br>ntfy]
```

## 設計で考えたこと

- **ぬいぐるみに入れない**: 最初はぬいぐるみに内蔵する案でしたが、寝床に柔らかい物を置くリスクと放熱を考え、棚に置く形に変えました。
- **画像を残さない**: 画像は動きがあった時だけ送り、既定ではディスクに保存しません。
- **費用を抑える**: 動き検知、顔検出、音声合成は Pi の中で行い、API に送る間隔にも下限を設けています。
- **夜は静かに**: 21時〜7時は表情を消し、声も出しません（通知は送ります）。
- **部品がなくても開発できる**: ディスプレイやサーボがない PC でも動き、テストも実行できます。

## 動かし方

Mac などの PC と Web カメラで試せます。[Anthropic の API キー](https://platform.claude.com/)が必要で、利用料がかかります。

```bash
./setup.sh            # 仮想環境と config.sh を作る
# config.sh に ANTHROPIC_API_KEY を書く
./run.sh --dry-run    # 通知せず、結果だけ表示する
./run.sh              # スマホにも通知する（ntfy アプリで NTFY_TOPIC を購読）
./run.sh --picam      # Raspberry Pi のカメラを使う
```

Raspberry Pi で使う追加の部品用ライブラリは [setup.sh](setup.sh) のコメントにあります。

## ハードウェア

Raspberry Pi 5 / Camera Module V3 NoIR / GC9A01 丸型ディスプレイ / PCA9685 + SG90 サーボ2個 / MAX98357A アンプ + スピーカー

配線は[配線図](wiring_diagram.svg)を見てください。サーボは起動時に大きな電流が流れるため、Pi とは別の電源を使います。

## ファイル

| ファイル | 役割 |
| --- | --- |
| `baby_watcher.py` | 本体。動き検知、AIの呼び出し、全体の流れ |
| `face.py` / `voice.py` / `neck.py` | 表情 / 音声 / 首振り |
| `tests/` | テスト（`pytest`） |

## 制作の記録（Qiita）

1. [設計編](https://qiita.com/Haradasn/items/5ca041c6fdf418092d59)
2. [組み立て準備編](https://qiita.com/Haradasn/items/c50b8a3028acaa2019c1)
3. [組み立て編](https://qiita.com/Haradasn/items/174280065559771228f7)
4. [首振り機構試行錯誤編](https://qiita.com/Haradasn/items/ba340803f2c369713a74)
5. [ソフトウェア仕上げ編](https://qiita.com/Haradasn/items/71afc844c2ec0460425e)

設計から実装まで Claude Code と一緒に進めました。

## ライセンス

[MIT](LICENSE)
