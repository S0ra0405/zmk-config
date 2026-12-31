# roBa — Windows JIS 記号対応版

分割キーボード roBa 用の ZMK ファームウェアです。右が親機、左が子機です。

元配列: [kumamuk-git/zmk-config-roBa](https://github.com/kumamuk-git/zmk-config-roBa)（コミット `6c37a6085e0db2d0dee2d1405b242a1df6dcb120`）。

この版は Windows のハードウェアキーボード配列「日本語キーボード (106/109 キー)」向けです。元の記号の位置は維持し、JIS のキーコードに合わせています。スペース長押しで NUM、左親指の変換キー短押しで日本語、右親指の無変換キー短押しで英数（元の IME 設定での動作）です。

- NUM の `_` は Shift + International 1（ろ）、`|` は Shift + International 3（円記号キー）。
- `~`、`@`、括弧類、引用符、演算子も JIS 用コードに修正しました。NUM の `@` に Shift を加えるとバッククォートになります。
- 数字は元のテンキーコードを維持しています。NumLock の状態に注意してください。
- Studio の保存済み設定が初期配列より優先される場合があります。変更前に Studio の設定と左右の UF2 をバックアップしてください。初期化用 UF2 は通常更新では使いません。
- 実機で英数入力に切り替え、メモ帳で記号入力と日本語／英数切り替えを確認してください。

## キー配列を変える

右側を USB で接続し、[ZMK Studio](https://zmk.studio/) または [DYA Studio](https://studio.dya.cormoran.works/) を開きます。初期配列では <kbd>変換</kbd> を押しながら <kbd>F</kbd> を押すと Studio のロックが解除されます。

キーを編集したら変更を保存してください。DYA Studio ではトラックボールや接続先ごとの配列も設定できます。

## ファームウェアを更新する

更新前に、現在の左右の UF2 ファイルを保管してください。Studio で保存した配列や設定は UF2 に含まれないため、別にバックアップします。

1. 初期配列を変える場合は、自分のリポジトリで [config/roBa.keymap](config/roBa.keymap) の `bindings` を編集し、GitHub にプッシュします。
2. GitHub Actions で成功したビルドを開き、Artifacts から `firmware` をダウンロードして展開します。
3. データ通信対応の USB ケーブルで片側だけを接続し、リセットボタンを素早く2回押します。
4. 表示されたドライブに、接続した側の UF2 をコピーします。再起動したら、同じビルドのもう一方の UF2 を使って反対側も更新します。

| 接続した側 | コピーするファイル |
|---|---|
| 右（親機） | `roBa_R-seeeduino_xiao_ble-zmk.uf2` |
| 左（子機） | `roBa_L-seeeduino_xiao_ble-zmk.uf2` |

**通常の更新では `settings_reset` を使わないでください。** 保存した配列や設定、BLE のペアリング情報が消えます。

[Studio の使い方と復旧手順](docs/usage.md) · [ビルドと保守](docs/maintenance.md)

## 初期配列

![roBa の初期配列](keymap-drawer/roBa.svg)
