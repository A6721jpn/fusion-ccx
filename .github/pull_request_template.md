## 概要と動機

<!-- 何を、なぜ変更するのかを簡潔に説明してください。 -->

## 関連 Issue・要件 ID

- 関連 Issue: <!-- 例: Closes #123 -->
- 要件 ID: <!-- 例: SYS-001, MSH-002。該当しない場合は理由を記載してください。 -->

## 変更範囲・互換性への影響

<!-- 変更する範囲と、変更しない範囲を記載してください。CalculiX solver element は C3D20R / C3D10、HEXA27 は SALOME-only の mesh_preview 専用、C3D27 は CalculiX solver で未対応であることを前提に、対応 version、error code、state、artifact、既存データや操作手順への影響も確認してください。 -->

## 検証

<!-- 実行した command と、その結果を記載してください。未実施の検証があれば理由も記載してください。 -->

```text
command:
result:
```

## 設計文書の同期

<!-- 同期判定を記入し、確認項目にチェックしてください。 -->

- 同期判定: <!-- 規範要件の変更あり / 変更なし -->
- [ ] 規範要件を変更した場合は正本 Markdown と説明用 HTML を同じ change set で更新し、要件 ID、version、target version、error code、element type、state、file inventory の意味を一致させました。変更していない場合は、正本に影響しないことを確認しました。

## ログ・生成物・秘密情報の確認

- [ ] ログ、ログへの path、bundle/job ID、エラー抜粋から秘密情報と個人情報を除去しました。
- [ ] commit に含まれる生成 artifact を確認し、必要なものだけを含めました。
- [ ] ソース、設定、文書、添付物に credential、token、秘密鍵などの秘密情報がないことを確認しました。
