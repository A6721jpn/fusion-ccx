# Fusion-SALOME-CalculiX Bridge

Fusion で CAD 面に付けた意味を形状改訂後も保ち、SALOME から CalculiX までの解析準備ループを自動化するためのプロジェクトです。

> [!IMPORTANT]
> 現在は**設計承認済み・実装未着手**です。インストール可能なリリースはまだありません。

## 対象環境

| 項目 | 対象 |
| --- | --- |
| OS | Windows 11 x64 |
| CAD | Windows 版 Fusion（Fusion 360 API を利用できる現行版） |
| プリプロセッサー | SALOME 9.16.x |
| ソルバー | CalculiX 2.23 |

## 処理の流れ

```text
Fusion の面タグ
  -> 不変の STEP / manifest bundle
  -> Bridge Runner
  -> ジョブごとに新規起動する SALOME
  -> CalculiX deck 生成 / 解析
  -> status と無加工のログ
```

Fusion Add-in は面タグ、事前検査、bundle 作成、ジョブ起動と状態表示を担当します。Bridge Runner はジョブのライフサイクルを管理し、新規 SALOME プロセスで面の再同定、メッシュ生成、品質検査を行った後、CalculiX の入力生成と解析を調整します。入力 bundle は公開後に変更せず、成功・失敗・取消のいずれでも status と生ログを残す設計です。

## 要素戦略

| 順序 | 種別 | 位置付け |
| --- | --- | --- |
| 1 | C3D20R | CalculiX 向けの既定要素。最初に実装する |
| 2 | C3D10 | C3D20R の受入れ後に追加する |
| preview | HEXA27 | SALOME 内の `mesh_preview` 専用。CalculiX へは渡さない |

C3D27 は CalculiX 2.23 の公式要素ではありません。HEXA27 から C3D20R への暗黙変換も行いません。

## 設計文書

- [規範設計仕様（Markdown）](docs/design/fusion-salome-calculix-bridge-design.md)
- [説明用スタンドアロン文書（HTML）](docs/design/fusion-salome-calculix-bridge-design.html)

要件の正本は Markdown 版です。要件を変更するときは、説明用 HTML も同じ変更で意味をそろえます。

## スコープ

対象は、Fusion の occurrence 固有の face tag、STEP と manifest の原子的な bundle、CAD 更新後の安全な面再同定、登録済み recipe による SALOME メッシュ、CalculiX deck と解析、構造化された状態、再現可能な生ログです。

次は現在の対象外です。

- macOS / Linux、remote または常駐 HTTP service、並列ジョブ
- 初見の任意 CAD を完全自動で all-hex 化する機能
- shell / beam、edge / vertex tag、Fusion 内の解析条件 GUI、結果の自動可視化
- 任意コマンド、任意 Python、raw CalculiX keyword を manifest から実行する機能

## ロードマップ

1. **現在:** 承認済み設計を公開し、開発契約を確立する。
2. 代表モデル 1 件で、Fusion の面タグから C3D20R 解析までの最初の working slice を完成する。
3. 同じ契約に C3D10 を追加する。
4. 必要性を確認してから、HEXA27 preview と後続モデル、宣言的な Template Registry を段階的に評価する。

## リポジトリ構成

```text
.
├── README.md
├── CONTRIBUTING.md
├── .gitignore
├── .gitattributes
└── docs/
    └── design/
        ├── fusion-salome-calculix-bridge-design.md
        └── fusion-salome-calculix-bridge-design.html
```

インストール、build、使用方法は、最初の working slice が実際に動作してから追加します。
