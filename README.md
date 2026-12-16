# websdr_util

衛星を選ぶと，その衛星が見えている公開の OpenWebRX 受信機すべてのウォーターフォールを，ドップラー偏移を補正して並べる．衛星の信号は 0 kHz の縦線になる．

## 画面

| 部分 | 内容 |
|---|---|
| 検索欄 | 衛星の選択．起動時は RS-44 の CW ビーコン，見える受信機が無ければ AO-73 のテレメトリ |
| 地図 | 受信機，地上軌跡，可視範囲．信号を検出した受信機は緑 |
| 局一覧 | 仰角と受信帯域．帯域外の局は受信帯域を選ぶと受信を始める |
| タイル | 局ごとのウォーターフォール．「音声」で復調音を再生 |

緑の基準は，直近 20 s を予測周波数で揃えて平均したスペクトルの ±5 kHz 内の最大値が，中央値より 5 dB 以上高いこと．

## セットアップ

Node.js 22 以上と pnpm を使う．

```sh
pnpm install
pnpm dev
```

`http://localhost:3000` を開く．`ws://` で配信する受信機に接続するため，`https` では配信しない．

受信帯域の切り替えは，その受信機を使用中の全員に及ぶ．

## データ

| データ | 出所 | 更新 |
|---|---|---|
| 受信機の一覧 `data/receivers.json` | receiverbook.de の OpenWebRX 受信機のうち，スペクトルを配信するもの | `pnpm survey` |
| 送信機の周波数・軌道要素 | SatNOGS DB の API | 起動中は 1時間ごと |
| SatNOGS DB に無い衛星 | `data/extra-satellites.json` | 手で追記 |

`data/extra-satellites.json` の形式:

```json
[
  {
    "id": "iss",
    "name": "ISS",
    "tle1": "1 25544U ...",
    "tle2": "2 25544 ...",
    "transmitters": [{ "id": "iss-repeater", "lowHz": 437800000, "highHz": 437800000, "mode": "FM" }]
  }
]
```

websdr.org の WebSDR は，クライアントのコードが再利用と解析を禁じているため対象にしていない．

## 検査

```sh
pnpm test
pnpm lint
pnpm typecheck
```
# websdr_util
# websdr_util
