# IgrDataGrid クリックした行の色を変更する方法

IgrDataGrid で、クリックした行の背景色を変更するサンプルです。
選択モード `selectionMode` を `SingleRow` にして、`cellSelectedBackground` に色を指定すると、選択した行の色が変わります。このサンプルでは `pink` を指定し、`activationMode` は `None` にしています。

詳しい解説は、KB 記事「[IgrDataGrid クリックした行の色を変更する方法](https://kb.jp.infragistics.com/?p=6455)」を参照してください。

## ポイント

- [src/MyGrid.tsx](src/MyGrid.tsx): `IgrDataGrid` に `selectionMode="SingleRow"`、`cellSelectedBackground="pink"`、`activationMode="None"` を指定しています。

## 実行方法

Node.js と npm が必要です。以下のコマンドで実行できます。

```powershell
npm install
npm start
```

このサンプルは、作成時点の版 (IgrDataGrid) のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
