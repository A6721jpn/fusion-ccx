# コントリビューションガイド

このリポジトリは現在、承認済み設計を実装へ移す前の段階です。規範要件は [Markdown 設計仕様](docs/design/fusion-salome-calculix-bridge-design.md) にあり、[HTML 版](docs/design/fusion-salome-calculix-bridge-design.html) はその説明用文書です。

## 変更の進め方

1. 影響を受ける要件 ID（例: `SYS-001`、`MSH-002`）を明記した Issue を作るか、既存 Issue をリンクします。
2. Issue に対応する短命な branch を作ります。
3. 要件を変更する場合は、規範 Markdown と説明用 HTML を同じ変更に含め、意味を一致させます。
4. C3D27 / HEXA27 の互換性、対応 version、error code、state 名、artifact 一覧を暗黙に変更しません。変更が必要なら、影響する要件 ID と移行上の影響を Issue と pull request に明記します。
5. pull request に実行した検証 command と結果を記載します。文書変更では link、要件 ID、version、互換性情報の整合も確認します。
6. solver 生成物、SALOME work directory、認証情報、secret、machine-local path を Git に含めません。

## Pull request の確認事項

- 変更範囲がリンク先 Issue と要件 ID に対応している。
- 規範内容を変えた場合、Markdown と HTML が同じ change set に含まれている。
- Windows 11 x64、Fusion、SALOME 9.16.x、CalculiX 2.23 という対象を意図せず変えていない。
- CalculiX 向けの C3D20R / C3D10 と、SALOME-only の HEXA27 preview を混同していない。
- error code、state 名、bundle と artifact の inventory に差分がある場合、その理由と互換性への影響を説明している。
- 検証 evidence と、未解決の制約または follow-up を記載している。

## ファイル衛生

生成データはリポジトリ外、または `.gitignore` に定めた local-only directory に置いてください。将来、solver や mesh の golden fixture を追加する場合は、レビュー可能な専用 fixture directory に最小限のファイルを意図的に追加し、由来と期待値を文書化します。

認証情報を誤って commit した場合は、履歴から消すだけでなく、直ちに無効化または rotate してください。個人の Fusion / SALOME / CalculiX install path や export root は共有設定に書き込まず、machine-local 設定として管理します。

実装 runtime、package manager、build system、CI はまだ選定していません。設計と最初の working slice に基づく別の合意なしに導入しないでください。
