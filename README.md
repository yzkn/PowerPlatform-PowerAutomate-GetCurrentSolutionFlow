# PowerPlatform-PowerAutomate-GetCurrentSolutionFlow

Power Automate クラウドフローが含まれているソリューションの名前などを取得する

---

フローがどのソリューションに含まれているかを、実行中に調べる子フローです。エラーの通知やログに、ソリューションの名前とバージョンを入れるときに使います。

## パッケージ

| ファイル | 内容 |
|---|---|
| `Solutions/GetCurrentSolution_1_1_0_0.zip` | ソリューション `GetCurrentSolution` 1.1.0.0 (アンマネージド)。現在のバージョン |
| `Solutions/src/` | 上のソリューションのソース。`pac solution pack` でパッケージに戻せる |
| `Solutions/GetCurrentSolution_1_0_0_0.zip` | 1.0.0.0。Dataverse の接続参照が含まれていない |
| `Flows/GetCurrentSolution.json` | 1.0.0.0 のフローの定義 |

ソリューションには、次の 2 つのフローが含まれています。

| フロー | 内容 |
|---|---|
| `GetCurrentSolution` | ソリューションを調べる子フロー |
| `CheckSolutionNameParentFlow` | 子フローの呼び出し方と、通知の本文の作り方のサンプル |

## 導入の手順

Microsoft Dataverse のある環境が必要です。Dataverse コネクタはプレミアムコネクタのため、対応するライセンスが必要です。

1. インポート先の環境に、Microsoft Dataverse の接続を作ります。
2. `Solutions/GetCurrentSolution_1_1_0_0.zip` をインポートし、接続参照に接続を割り当てます。
3. 2 つのフローがオンになっていることを確認します。

## 使い方

ソリューションの中のフローに [子フローの実行] アクションを追加し、`GetCurrentSolution` を選びます。

### 入力

| 名前 | 内容 |
|---|---|
| `ObjectId` | 調べるフローの ID。呼び出し元のフローを調べるときは、次の式を指定する |

```text
workflow()?['tags']?['xrmWorkflowId']
```

`ObjectId` を省略すると、子フロー `GetCurrentSolution` 自身を調べます。

### 出力

| 名前 | 内容 |
|---|---|
| `solutionuniquename` | 見つかった最初のソリューションの一意の名前 |
| `solutions` | 見つかったすべてのソリューション。JSON の文字列 |
| `count` | 見つかったソリューションの数 |
| `result` | 見つかった最初のソリューションの行。JSON の文字列 |
| `workflow` | 子フローの `workflow()` の値。JSON の文字列 |
| `message` | 見つからないときと失敗したときの理由。それ以外は空 |

`solutions` は次のようになります。`ismanaged` は、マネージドソリューションのとき `true` です。

```json
[
    {
        "uniquename": "GetCurrentSolution",
        "friendlyname": "GetCurrentSolution",
        "version": "1.1.0.0",
        "ismanaged": false
    }
]
```

すべてのコンポーネントが含まれる `Active`、`Default`、`Basic` は、結果から除きます。ほかのソリューションに含まれていないときは、`count` が 0 になり、`message` に理由が入ります。この場合、フローは失敗しません。

`ObjectId` の形式が正しくないときや、Dataverse を読み取れないときは、状態コード 400 と `message` を返し、呼び出し元の [子フローの実行] も失敗します。

### 例: エラーの通知に入れる

失敗したときに実行する処理で子フローを呼び出し、通知の本文に次の情報を入れます。`CheckSolutionNameParentFlow` のアクション `通知の本文の例` に、同じ式があります。

| 項目 | 式 |
|---|---|
| フローの名前 | `workflow()?['tags']?['flowDisplayName']` |
| 環境 ID | `workflow()?['tags']?['environmentName']` |
| ソリューション | `body('子フローの実行')?['solutions']` を `json()` で変換し、[選択] アクションで名前とバージョンを取り出す |
| 実行の詳細の URL | `concat('https://make.powerautomate.com/environments/', workflow()?['tags']?['environmentName'], '/flows/', workflow()?['name'], '/runs/', workflow()?['run']?['name'])` |

## 1.1.0.0 の変更

- 複数のソリューションに含まれているときに、すべてを返すようにしました。1.0.0.0 では最初の 1 件だけを調べていたため、`Active` や `Default` が返る可能性がありました。
- 見つからないときに、失敗せずに理由を返すようにしました。
- 出力に `solutions`、`count`、`message` を追加しました。以前の出力の名前は変えていません。
- Dataverse の接続参照をソリューションに含めました。
