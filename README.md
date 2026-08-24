# Govee H6072 (Lyra) BLE macros for Nature Remo

[Nature Remo の機器拡張マクロ](https://engineering.nature.global/entry/introduce-device-extension-macro)
で Govee H6072 (Lyra) をオン/オフするためのマクロ XML。

| ファイル | 動作 |
| --- | --- |
| [`govee_h6072_on.xml`](govee_h6072_on.xml) | 点灯 |
| [`govee_h6072_off.xml`](govee_h6072_off.xml) | 消灯 |

## 使い方

1. Nature Remo アプリで新しい家電を追加 → Bluetooth デバイスをスキャンし、
   `Govee_H6072_XXXX` を登録する
2. ボタン追加画面の「PUBLIC GITHUB URL」に下記を入力し、「動作のテスト」で確認して保存

   ```
   https://github.com/sohsatoh/govee-h6072-ble-macro/blob/main/govee_h6072_on.xml
   https://github.com/sohsatoh/govee-h6072-ble-macro/blob/main/govee_h6072_off.xml
   ```

対応機種は Nature Remo 3 / mini 2 / mini 2 Premium / Lapis、Nature Remo アプリ 31.1.1 以降。

## プロトコル（実測）

| 項目 | 値 |
| --- | --- |
| Service UUID | `00010203-0405-0607-0809-0a0b0c0d1910` |
| Command characteristic (write) | `00010203-0405-0607-0809-0a0b0c0d2b11` |
| Notify characteristic (応答) | `00010203-0405-0607-0809-0a0b0c0d2b10` |

パケットは常に 20 バイト固定長で、末尾 1 バイトは先頭 19 バイトの XOR。

| 用途 | バイト列 |
| --- | --- |
| ON | `3301010000000000000000000000000000000033` |
| OFF | `3301000000000000000000000000000000000032` |
| 状態問い合わせ | `aa010000000000000000000000000000000000ab` |

状態問い合わせの応答は notify characteristic に返り、3 バイト目が `01` = ON / `00` = OFF。

実機 (`Govee_H6072_231C`) で確認したこと:

- 平文で通る。暗号化・認証・ペアリングは不要
- `WRITE_REQUEST` / `WRITE_COMMAND` どちらでも効く
- notify を購読していなくても書き込みは効く
- 接続直後に書いて即切断しても反映される（sleep やハンドシェイクは不要）

## 注意

- H6072 は同時に 1 接続しか受け付けない。Govee アプリが繋いでいると Remo から操作できない
- マクロには connect/disconnect がないため、トグルは作れない（ON / OFF で 2 ボタン）
- この XML は [swift-ble-macro-cli](https://github.com/Kuniwak/swift-ble-macro-cli) で
  `validate` と `run` を通し、実機の点灯/消灯まで確認済み。ただしこれは Remo 互換の
  解釈系での確認であり、Remo 本体での動作は最終的にアプリの「動作のテスト」で確認すること

## 出典

- [Nature Remo BLE マクロあらため機器拡張マクロが正式リリースされました](https://engineering.nature.global/entry/introduce-device-extension-macro)
- [Nature Remo BLE マクロベータテスト機能をちょっと深堀り](https://engineering.nature.global/entry/ble-macro-beta-operation)
- [nRF Connect Macros のスキーマ](https://github.com/NordicSemiconductor/Android-nRF-Connect/blob/main/documentation/Macros/README.md)
- [KunaalKumar/Govee-H6072-Reverse-Engineering](https://github.com/KunaalKumar/Govee-H6072-Reverse-Engineering)
