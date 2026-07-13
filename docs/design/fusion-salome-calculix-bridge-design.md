---
document_id: FSCB-DESIGN-001
title: Fusion-SALOME-CalculiX ワンクリックCAEブリッジ 設計仕様
version: 0.1.0
status: approved-design-with-c3d27-compatibility-correction
date: 2026-07-13
language: ja-JP
canonical_content: true
target_platform: Windows 11 x64
target_versions:
  fusion: current Windows release with Fusion 360 API
  salome: 9.16.x
  calculix: 2.23
---

# Fusion-SALOME-CalculiX ワンクリックCAEブリッジ 設計仕様

## 0. 文書の役割

この文書は、Fusionで意味付けしたCAD面を、SALOMEで再認識・再メッシュし、CalculiXへ投入するWindows専用システムの設計上の正本である。対象読者は実装担当LLMおよび開発者である。

本書では次の語を規範語として使用する。

- **必須**: 実装が満たさなければならない。
- **禁止**: 実装してはならない。
- **既定**: ユーザーが変更しない場合の値である。
- **将来**: Bプロトタイプの受入れ条件には含まれない。

## 1. 目的と結論

### 1.1 解決する課題

CAD形状を解析結果に応じて微修正するたびに、CAE側でSTEPを読み直し、境界条件面を選び直し、メッシュとCalculiX入力を再作成する作業が発生している。本システムは、Fusion内で付与した意味タグをCAD更新後も追跡し、安全に再解析へ引き渡すことで、この反復作業をワンクリック化する。

### 1.2 採用する方式

採用案は **Bを実行核とし、将来CをBの上に載せる構成** である。

- **B: モデル別Pythonレシピ方式**。毎回新規SALOMEプロセスを起動し、登録済みModel RecipeとAnalysis Recipeで処理する。
- **C: 宣言的テンプレート方式**。複数解析テンプレートを製品化するとき、Bの制約付き設定層として追加する。
- STEPとJSON manifestからなる不変bundleをデータ契約の正本とする。
- FusionからSALOME APIを直接呼ばない。ローカルBridge Runnerを介する。
- 不確かな面対応を推測して解析を続けない。曖昧・欠落・分割・結合は必ず停止する。

### 1.3 C3D27に関する互換性訂正

検討時にはC3D27を選択可能要素に含めたが、CalculiX 2.23の公式`*ELEMENT`仕様にC3D27は存在しない。brickは8節点系と20節点系までである。一方、SALOMEは27節点HEXA27を生成できる。このため、製品UIと内部契約を次のように訂正する。

- CalculiXへそのまま投入できる`solver_element_type`はC3D20RとC3D10だけとする。
- 27節点meshは別軸の`salome_mesh_type = HEXA27`かつ`run_action = mesh_preview`として選択可能とするが、表示名をC3D27にしてはならない。
- `run_request.action = mesh_preview`とHEXA27の組合せはSALOME mesh artifactを保存して成功とする。`prepare_and_run`とHEXA27の組合せだけをpreflightで`E_ELEMENT_UNSUPPORTED_CCX`として拒否する。
- HEXA27からC3D20Rへの節点削除変換は、ユーザーが明示した別機能としてのみ将来許可できる。既定の自動変換は禁止し、変換後に全mesh品質検査を再実行する。
- C3D27をCalculiXで直接解くにはsolver本体の新要素またはuser element開発が必要であり、本仕様の範囲外とする。

### 1.4 一文で表す処理

```text
Fusionで面タグ付け
  -> STEP + manifestを原子的に保存
  -> Bridge Runnerを非同期起動
  -> 新規SALOMEで面を再同定してHEXABLOCKを実行
  -> CalculiX deckを生成
  -> ccxを実行
  -> statusと全ログをFusionへ返す
```

## 2. 規範要件一覧

以下のIDと内容は、MD版とHTML版の内容一致確認に使用する。

| 要件ID | 規範内容 |
|---|---|
| SYS-001 | 対象はWindows 11 x64、同一PC上のFusion、SALOME 9.16.x、CalculiX 2.23とする。 |
| SYS-002 | Bを決定論的な実行核とし、将来CをB上の制約付き宣言層として実装する。 |
| SYS-003 | Fusionの「CalculiX解析」1操作でbundle作成、SALOME処理、deck生成、ccx実行、結果通知まで行う。 |
| SYS-004 | Bridgeは非同期CLIとして起動し、Fusionはstatus JSONをpollする。HTTP常駐サービスはBでは使わない。 |
| SYS-005 | 全体で同時に1ジョブだけ許可し、競合はE_JOB_BUSYとする。Fusion終了後もジョブは継続し、取消時は子プロセス木を終了してbundleを残す。 |
| TAG-001 | Bのタグ対象はsolid bodyのfaceだけとし、タグはoccurrence固有とする。 |
| TAG-002 | タグは不変UUID、可変のASCII名、分類を持ち、名前は`[A-Z][A-Z0-9_]{0,63}`かつ大文字小文字を無視して一意とする。 |
| TAG-003 | 1タグは1面以上を含められ、1面は複数タグに所属できる。分類はconstraint、load、contact、genericとする。 |
| TAG-004 | Design-level JSON registryを正本とし、Fusion Selection Set `CCX::<NAME>`は可視化用mirrorに限定する。 |
| TAG-005 | STEP出力前に全タグをexactly-oneで解決し、面の分割・結合・欠落時はE_TAG_TOPOLOGY_CHANGEDで停止し、STEP、manifest、READYを公開しない。 |
| TAG-006 | Fusionは接触候補面だけをタグ付けし、接触ペア、primary/secondary、摩擦等はAnalysis Recipeで定義する。 |
| CFG-001 | Fusionコマンドは「面タグを設定」「面タグを管理」「CalculiX解析」「設定」の4つとする。 |
| CFG-002 | 既定出力先は`%USERPROFILE%\\Documents\\FusionCalculiXBridge`、全体設定は`%APPDATA%\\FusionCalculiXBridge\\settings.json`に保存し、設定画面で変更可能にする。 |
| BND-001 | bundleは`<root>/<design>/<timestamp>_<bundle-id>/`に保存し、入力を不変とする。必須項目はgeometry.step、manifest.cae.json、READY、status.cae.json、output、logsである。 |
| BND-002 | `.staging`でSTEP出力、成功・サイズ・SHA-256・schemaを検査し、output/logsとaccepted statusを初期化してfinalへ移動した後にREADYを最後に作る。 |
| BND-003 | manifestは登録済みrecipe IDだけを参照し、任意コマンド、任意Python、許可外の絶対パス、raw CalculiX keywordを受け付けない。 |
| BND-004 | STEPは`wantTempIds=true`で出力するがtemp IDをbundle内の補助キーに限定し、永続IDとして扱わない。 |
| BND-005 | 単位はmm、mm2、radを明示し、SALOME import後に検証する。不一致はE_UNIT_MISMATCHで停止し、自動scaleしない。 |
| MAP-001 | solidとfaceの照合はIDや列順に依存せず、幾何signature、配置、隣接関係を用いる。 |
| MAP-002 | 照合は最低scoreと第2候補との差の両方を満たす必要があり、未発見・複数候補・曖昧は停止する。face番号順へのfallbackは禁止する。 |
| MAP-003 | 寸法・位置の変更は許可するがsolid/face/edgeの分割・結合とタグ面欠落はtopology contract違反として停止し、face_mapping_report.jsonを保存する。 |
| RUN-001 | Fusion Add-in、Bundle Writer、Bridge Runner、SALOME Adapter、Model Recipe、Mesh Exporter、Analysis Recipe/Deck Builderの責務を分離する。 |
| RUN-002 | SALOMEは各ジョブで新規起動し、既存HDFを入力として再利用しない。HDFは診断snapshotにだけ使用する。 |
| RUN-003 | Model Recipeは限定Contextを通じてgeometry準備、mesh、group、validationだけを行い、プロセス起動、manifest直接読込、ccx実行、任意出力、status更新を行わない。 |
| MSH-001 | HEXの既定generatorはHEXABLOCKとする。SMESH Map/SweepはModel Recipe内の補助として利用可能とする。 |
| MSH-002 | CalculiX実行用の選択可能要素はC3D20RとC3D10、既定はC3D20R、実装順はC3D20R、C3D10とする。SALOME-onlyのHEXA27は別mesh typeかつmesh_previewとしてのみ扱う。 |
| MSH-003 | C3D20RはHE8からHEXA20、C3D10はTET4からTETRA10へmesh全体を二次化し、部分変換による非適合meshを禁止する。prepare_and_runでのHEXA27はE_ELEMENT_UNSUPPORTED_CCXで停止する。 |
| MSH-004 | exporterはSALOME/MED connectivityをCalculiXへ変換し、C3D20RのS1-S6とC3D10のS1-S4を正しく対応付ける。HEXA27をC3D27としてexportしてはならない。 |
| MSH-005 | meshは選択要素のみ、未mesh solidなし、非正体積なし、scaled Jacobianが0超かつrecipe最小閾値以上、全二次節点を用いたdetJ正、非空group、全material volumeの条件を満たす必要がある。 |
| ANA-001 | mesh_recipe_id、analysis_recipe_id、solver_element_type、salome_mesh_typeを分離し、Analysis Recipeはoccurrence UUIDとsemantic groupだけを参照する。 |
| ANA-002 | `job.inp`は`mesh.inc`、`physics.inc`、`output.inc`をincludeし、全volumeにmaterialを一意に割り当てる。 |
| ANA-003 | 共通の型付きDeck Builderを既定とし、高度な非線形keywordは信頼済み登録`.inc`だけをescape hatchとして許可する。manifestからraw keywordを渡してはならない。 |
| ANA-004 | 線形静解析、幾何学的非線形、接触非線形、材料非線形とその組合せを表現できる設計とし、B最初のrecipeは必要な実モデルを実装する。 |
| ANA-005 | ccx成功はexit code 0だけでなくfatalなし、STA完了、非線形収束、必要なFRD/DATの非空をすべて確認する。 |
| LOG-001 | 成功・失敗・取消のすべてでSALOMEとccxのstdout/stderr生ログを同時drainし、無加工・無切捨てで保存する。 |
| LOG-002 | 実行前の空き容量検査を必須とし、エラー時はSALOME作業directory、部分HDF/MED/mesh.inc、実行command、安全な環境情報、各ログのhash・size・時刻・complete状態を可能な限り保持する。 |
| ERR-001 | 全失敗はcode、stage、message、nullable tag、timestamp、retryable、process情報、details_filesを持つ構造化errorとしてstatusに記録する。 |
| SEC-001 | network不要、管理者権限不要、登録済みrecipeのみ、export root外path拒否、実行fileのversion検査、current-user限定ACL、secret非継承を必須とする。 |
| TST-001 | registry、bundle原子性、schema/hash、matching、topology、atomic state、log/error、deck、connectivity/surface mapping、quadratic projection/Jacobianをunit testする。 |
| TST-002 | C3D20R/C3D10、HEXA27 mesh_preview成功、HEXA27のccx export拒否、2 body contact、寸法更新追従、タグ面分割停止、曖昧照合停止、mesh/material/runtime異常停止をintegration testする。 |
| EVO-001 | B受入れ後にCのTemplate Registryを追加し、2件目・3件目のモデルから共通宣言を抽出する。汎用SALOME DSLは作らない。 |
| SCP-001 | BではMac/Linux、remote、HTTP service、並列job、任意CADの完全自動HEX、shell/beam、edge/vertex tag、physics GUI、結果可視化を対象外とする。 |

## 3. 対象範囲

### 3.1 Bで実現するもの

- Fusionからの複数solid STEP出力。
- occurrence固有のface tag管理。
- 境界条件候補面、荷重候補面、接触候補面のsemantic group化。
- CAD寸法変更後の再照合。
- HEXABLOCKを既定とするhex mesh生成。
- C3D20Rの先行実装、次いでC3D10。SALOME-onlyのHEXA27は互換性gate付きpreviewとして分離する。
- CalculiXの線形および非線形構造解析deck生成と実行。
- 接触、幾何学的非線形、材料非線形を組み合わせられるAnalysis Recipe契約。
- 状態表示、取消、再現可能な全ログ保存。

### 3.2 Bで実現しないもの

- Mac/Linux対応、remote/server実行、HTTP常駐service、並列job。
- 初見の任意STEPを自動でblockingしてall-hex化する機能。
- shell、beam、edge tag、vertex tag、body tagのGUI。
- Fusion上での荷重値、拘束DOF、材料定数、接触係数の編集。
- FRDの自動可視化またはpostprocessor。Bでは出力folderを開くまでとする。
- 全モデルに共通する汎用SALOME DSL。

## 4. システム構成と責務

### 4.1 Component一覧

| Component | 必須責務 | 禁止事項 |
|---|---|---|
| Fusion Add-in | tag UI、registry、preflight、export、job起動、status表示 | SALOME API直接呼出し、解析physicsの保持 |
| Bundle Writer | staging、hash、schema、原子的publish、READY作成 | 不完全bundleの公開 |
| Bridge Runner | lifecycle、lock、version/path検査、child process、cancel、status | geometry固有ロジック |
| SALOME Adapter | 新規SALOME起動、STEP import、照合、recipe呼出し | 過去SALOME IDの信頼 |
| Model Recipe | partition/association、HEXABLOCKまたはTET4 base、group、mesh validation | process lifecycle、ccx、status、任意file出力 |
| Mesh Exporter | connectivity、element type、set/surfaceを`mesh.inc`へ変換 | physics keyword生成 |
| Analysis Recipe | material、BC、load、contact、step、outputの型付き定義 | node/element/SALOME ID参照 |
| Deck Builder | `physics.inc`、`output.inc`、`job.inp`生成 | manifest由来raw keywordの挿入 |
| CalculiX Runner | ccx起動、収束と結果の検査、raw log保存 | exit codeだけで成功判定 |

### 4.2 処理sequence

```text
User
  -> Fusion Add-in: CalculiX解析
  -> Tag Preflight: registryの全memberをexactly-one解決
  -> Bundle Writer: .stagingにSTEPとmanifestを作成
  -> Bundle Writer: hash/schema検査、final移動、READY作成
  -> Bridge Runner: cae-bridge.exe run "<bundle-directory>"
  -> SALOME Adapter: fresh SALOME起動、STEP import、unit検査
  -> Matcher: solid照合、face照合、report保存
  -> Model Recipe: geometry準備、mesh、group、quality検査
  -> Mesh Exporter: mesh.inc
  -> Analysis Recipe + Deck Builder: physics.inc/output.inc/job.inp
  -> CalculiX Runner: ccx、収束検査、結果検査
  -> Bridge Runner: status.cae.json更新
  -> Fusion Add-in: 成功/失敗表示、output folderを開く
```

## 5. Fusion Add-in設計

### 5.1 Toolbar command

1. **面タグを設定**: 選択face群へ新規または既存tagを割り当てる。
2. **面タグを管理**: tag名、分類、member、健全性を一覧・編集する。
3. **CalculiX解析**: preflightからccx job投入までを開始する。
4. **設定**: export root、SALOME path、ccx path、既定solver element、既定SALOME mesh type、登録recipeを編集する。

### 5.2 Tag registry

registryはFusion Designに紐付くJSONを正本とする。memberは少なくとも次を保持する。

```json
{
  "tag_id": "immutable-uuid",
  "name": "FIXED_END",
  "kind": "constraint",
  "members": [
    {
      "occurrence_id": "immutable-occurrence-uuid",
      "occurrence_token": "fusion-entity-token",
      "occurrence_path": "Root/Bracket:1",
      "native_face_token": "fusion-face-token"
    }
  ]
}
```

- name変更後も`tag_id`は変えない。
- occurrenceを別instanceへ複製してもtagは自動でcomponent全体へ広げない。
- Selection Set `CCX::<NAME>`はユーザーの視認性のためregistryから再生成できるmirrorとする。
- Selection Setの変更をregistryへ自動逆流させない。

### 5.3 Preflight

`CalculiX解析`実行時、STEPを作る前に全memberのtokenをFusion内で解決する。

- 解決数が1: 継続。
- 解決数が0、または旧1面が複数面へsplit: `E_TAG_TOPOLOGY_CHANGED`。
- 複数旧面が1面へmergeしたと推定: `E_TAG_TOPOLOGY_CHANGED`。
- 異常faceをhighlightし、ユーザーへ再指定を要求する。
- エラー時はSTEP、manifest、READYを公開しない。

寸法または位置だけが変わり、同じ1 faceとしてFusionが追跡できる場合は許可する。

### 5.4 設定scope

- global設定: export root、実行file path、既定`solver_element_type`、既定`salome_mesh_type`、登録recipe catalog。
- design設定: `mesh_recipe_id`、`analysis_recipe_id`、`solver_element_type`、`salome_mesh_type`、`run_action`。
- Bではdesign別export root overrideを設けない。

## 6. Bundle契約

### 6.1 Directory layout

```text
%USERPROFILE%\Documents\FusionCalculiXBridge\
  <design>\
    <timestamp>_<bundle-id>\
      geometry.step
      manifest.cae.json
      READY
      status.cae.json
      output\
        mesh.med
        salome_study.hdf
        job.inp
        mesh.inc
        physics.inc
        output.inc
        *.frd
        *.dat
        *.sta
      logs\
```

入力`geometry.step`と`manifest.cae.json`は公開後に変更しない。再実行またはCAD更新は新bundleを作る。

### 6.2 原子的publish

1. `<root>/.staging/<bundle-id>`を作る。
2. `wantTempIds=true`で`geometry.step`を出力する。
3. export成功、非zero size、SHA-256を確認する。
4. `manifest.cae.json`をJSON Schemaで検査する。
5. 空の`output/`と`logs/`を作り、`status.cae.json`を`accepted`で初期化する。
6. staging directoryをfinal directoryへ移動する。
7. `READY`を最後に作る。
8. `cae-bridge.exe run "<bundle-directory>"`を非同期起動する。

Bridgeは以後のstatus更新を同一directory内の一時fileへ書いてからrenameし、読取り側に部分JSONを見せない。Fusionは一時的なshare violationまたはrename間の読取り失敗を短時間retryする。

### 6.3 Manifestの必須情報

```json
{
  "schema_version": "1.0.0",
  "bundle_id": "uuid",
  "source": {
    "design_id": "fusion-document-id",
    "design_name": "Bracket",
    "fusion_version": "..."
  },
  "units": {"length": "mm", "area": "mm2", "angle": "rad"},
  "geometry": {
    "file": "geometry.step",
    "sha256": "...",
    "size_bytes": 123456,
    "step_temp_ids_included": true,
    "body_count": 2
  },
  "run_request": {
    "action": "prepare_and_run",
    "mesh_recipe_id": "bracket-hex-v1",
    "analysis_recipe_id": "bracket-contact-v1"
  },
  "mesh_request": {
    "solver_element_type": "C3D20R",
    "salome_mesh_type": "HEXA20"
  },
  "occurrences": [],
  "face_sets": []
}
```

有効な組合せは次に限定する。

| run_request.action | analysis_recipe_id | solver_element_type | salome_mesh_type | 結果 |
|---|---|---|---|---|
| prepare_and_run | 登録済みID、必須 | C3D20R | HEXA20 | ccxまで実行 |
| prepare_and_run | 登録済みID、必須 | C3D10 | TETRA10 | ccxまで実行 |
| mesh_preview | null、必須 | null | HEXA27 | `mesh.med`と`salome_study.hdf`を保存し、ccxは起動しない |

`prepare_and_run`とHEXA27を組み合わせた場合は、meshing前の互換性検査で`E_ELEMENT_UNSUPPORTED_CCX`とする。暗黙にC3D20Rへ変換してはならない。

Design設定の`run_action`はmanifestの`run_request.action`へそのままserializeする。`mesh_recipe_id`は全actionで必須である。JSON Schemaはactionごとの上表をconditional validationし、`mesh_preview`では`analysis_recipe_id`と`solver_element_type`をJSON `null`として必須にする。

### 6.4 Geometry signature

各occurrence/solidにはUUID、token、path、component/body名、transform、volume、centroid、bbox、face/edge/solid数、surface-type histogram、topology fingerprintを保存する。

各tagged face memberには次を保存する。

- tag UUID、name、kind。
- occurrence/body参照。
- Fusion native tokenとSTEP temp ID。
- surface type、area、centroid、bbox。
- 面上のpoint、outward normal。
- edge count、loop count、adjacent-face signature。

曲面の面積重心が面上にない場合があるため、`centroid`と面上の`point`を別に持つ。

### 6.5 Status state machine

```text
accepted
  -> validating
  -> importing
  -> matching_faces
  -> building_geometry
  -> meshing
       |-- prepare_and_run -> exporting_ccx -> running_ccx -> succeeded
       `-- mesh_preview -------------------------------> succeeded

いずれのactive stateからも failed、または cancelling -> cancelled へ遷移可能
```

`mesh_preview`の成功条件は、Model Recipeの全validation合格、`output/mesh.med`と`output/salome_study.hdf`の存在・非zero size、`status.result_kind = "mesh_preview"`である。ccx fileは要求せず、ccx processを起動しない。

## 7. SALOME処理と再照合

### 7.1 Fresh-session原則

- jobごとに新規SALOME processを起動する。
- 既存study/HDFのentity ID、選択状態、meshを入力として再利用しない。
- HDFは失敗調査用のsnapshotとしてのみ保存する。
- STEP import直後にbody数、bbox、volume等から単位を検査する。単位不一致を自動補正しない。

### 7.2 Solid matching

候補solidを次の特徴でscoreする。

- face/edge/solid数。
- volume、centroid、bbox。
- surface-type histogram。
- adjacency signature。
- assembly occurrence transform。

### 7.3 Face matching

matched solid内の候補faceを次の特徴でscoreする。

- surface type。
- area、bbox。
- transformed point-on-faceとoutward normal。
- edge count、loop count。
- adjacent-face signature。

採用条件は`score >= recipe.minimum_score`かつ`best_score - second_score >= recipe.ambiguity_margin`である。満たさない場合は自動選択せず停止する。

### 7.4 Topology contract

各Model Recipeは許容するtopology範囲を明示する。

- 許可: 寸法、位置、面積、bboxの連続的変化。
- 不許可: expected solid/face/edgeのsplit/merge、tag member欠落、想定外の接続関係。

照合結果、候補score、採否理由を`logs/face_mapping_report.json`へ保存する。

## 8. Model Recipeとmesh

### 8.1 Interface

```python
class ModelRecipe:
    recipe_id: str
    recipe_version: str
    supported_solver_element_types: set[str]
    supported_salome_mesh_types: set[str]

    def validate_input(self, context): ...
    def prepare_geometry(self, context): ...
    def build_mesh(self, context): ...
    def build_groups(self, context): ...
    def validate_mesh(self, context): ...
```

`context`はschema検査済みのgeometry、matched semantic face set、mesh request、制限されたlogger/output APIだけを提供する。recipeに任意のmanifest pathやprocess APIを渡さない。

### 8.2 Element strategy

| CalculiX要素 | Base mesh | SALOME変換 | CalculiX surface | 実装順 |
|---|---|---|---|---:|
| C3D20R | HEXABLOCK HE8 | mesh全体をHEXA20へ二次化 | S1-S6 | 1 |
| C3D10 | TET4（例: Netgen経路） | mesh全体をTETRA10へ二次化 | S1-S4 | 2 |
| HEXA27（SALOME-only） | HEXABLOCK HE8 | mesh全体をHEXA27へtri-quadratic化 | CalculiX 2.23へ直接export不可 | preview |

- 既定はC3D20R。
- HEX方式の既定generatorはHEXABLOCK。
- SMESH Map/Sweepはrecipe内でHEXABLOCK用geometry準備等の補助に使える。
- meshの一部だけを二次化して非適合interfaceを作ってはならない。
- exporterはSALOME/MED node orderとCalculiX node orderの差を明示mappingする。
- UIで`C3D27`というsolver element名を表示しない。必要なら`HEXA27（CalculiX非対応）`と表示する。
- HEXA27からC3D20Rへの明示的downgrade機能を将来追加する場合、元の27節点要素とは異なる要素になることをUIとmanifestに記録し、変換後の品質を再検査する。
- 二次化はmesh全体に対し、HEXA20/C3D20RとTETRA10/C3D10では`mesh.ConvertToQuadratic(theForce3d=0, theToBiQuad=False)`、HEXA27 previewでは`mesh.ConvertToQuadratic(theForce3d=0, theToBiQuad=True)`を使う。`theForce3d=1`による暗黙の弦中点配置は禁止する。
- 二次化前に`HasShapeToMesh()`だけでなく、境界nodeとCAD subshapeのassociationを検査する。変換後は全境界中間節点から対応CAD edge/faceまでの距離がModel Recipeの`quadratic_projection_tolerance`以下であることを検査する。associationがない場合はModel Recipeが明示的CAD投影と同じ距離検査を実装するか、`E_MESH_FAILED`で停止する。

### 8.3 Connectivity規範候補とrelease gate

次の1-based配列はSALOME MED規約とCalculiX 2.23公式図から導出した規範候補である。SALOME 9.16.xの実出力を使う1要素golden fixtureが全node、全surface法線、detJを通るまでexporterをreleaseしてはならない。不一致時は配列を推測修正せず、fixture、仕様、exporterを同じchange setで更新する。

```text
HEX20 CCX <- SALOME:
1,4,3,2,5,8,7,6,12,11,10,9,16,15,14,13,17,20,19,18

TETRA10 CCX <- SALOME:
1,3,2,4,7,6,5,8,10,9
```

CalculiX surface番号は、SALOME face IDを直接変換せず、connectivity変換後のcorner-node集合で次の面を同定する。

```text
HEX:
S1 1-2-3-4   S2 5-8-7-6   S3 1-5-6-2
S4 2-6-7-3   S5 3-7-8-4   S6 4-8-5-1

TET:
S1 1-2-3   S2 1-4-2   S3 2-4-3   S4 3-4-1
```

### 8.4 Mesh validation

CalculiX deck生成前に次を全件確認する。

1. volume elementが選択されたelement typeだけで構成される。
2. 未mesh solidがない。
3. 非正体積および0以下のscaled Jacobianがない。
4. scaled JacobianがModel Recipeの`minimum_scaled_jacobian`以上である。
5. BC/load/contact用groupが非空である。
6. 全volumeがmaterial groupに一意に所属する。
7. element surface mappingのorientationが期待と一致する。
8. 最終connectivity変換後、C3D20Rは2 x 2 x 2積分点、C3D10は4積分点のすべてで`detJ > eps_J`を満たす。この独立計算は二次形状関数と全20節点または全10節点を使用する。

SALOME Scaled Jacobianが0以下、非正体積、または`minimum_scaled_jacobian`未満ならhard failとする。任意の`warning_scaled_jacobian`をそれより高く設定して警告を出せる。両閾値はModel Recipeで設定し、全モデル共通値を固定しない。

`eps_J`は固定絶対値にしない。要素corner edgeの最大長を`h_e`、Model Recipeの無次元値を`detj_relative_tolerance = tau_J`として、各要素に`eps_J = tau_J * h_e^3`を用いる。

## 9. Analysis RecipeとCalculiX deck

### 9.1 Interfaceと参照規則

Analysis Recipeは型付きinterfaceで次を定義する。

```python
class AnalysisRecipe:
    recipe_id: str
    recipe_version: str

    def validate_model(self, model): ...
    def define_materials(self, model): ...
    def define_boundaries(self, model): ...
    def define_loads(self, model): ...
    def define_contacts(self, model): ...
    def define_steps(self, model): ...
    def define_outputs(self, model): ...
```

参照に使えるのはoccurrence UUID、tag UUID/name、semantic volume/surface groupだけである。node ID、element ID、SALOME IDは禁止する。

### 9.2 Deck分割

```text
job.inp
  *INCLUDE, INPUT=mesh.inc
  *INCLUDE, INPUT=physics.inc
  *INCLUDE, INPUT=output.inc
```

- `mesh.inc`: node、element、NSET、ELSET、SURFACE。
- `physics.inc`: material、section、boundary、load、contact、step。
- `output.inc`: node/element/contact output要求。

全volumeはmaterialをちょうど1つ持つ。未割当と競合割当はdeck生成前に停止する。

### 9.3 非線形表現

型付きDeck Builderは、線形静解析、`NLGEOM`を含む幾何学的非線形、surface contact、材料非線形、およびそれらの組合せを表現できる設計とする。Bの初期実装ですべてのCalculiX keywordをGUI化する必要はない。必要な実モデルをAnalysis Recipeで実装する。

型付きAPIで表せない高度なkeywordには、開発者がcatalogへ事前登録した信頼済み`.inc`だけを挿入できる。manifestからfile pathやraw keywordを注入してはならない。

### 9.4 Contact validation

- primary/secondary surfaceが存在し非空である。
- 同じsurfaceを両側へ誤指定していない。
- element typeとsurface mappingが対応する。
- orientationと面積が妥当である。
- CalculiX内のsurface名が一意である。

### 9.5 Solver success

次をすべて満たす場合だけ`succeeded`とする。

1. ccx process exit codeが0。
2. stdout/stderrと生成fileにfatal errorがない。
3. `.sta`が解析step完了を示す。
4. 非線形解析は収束完了している。
5. recipeが要求する`.frd`と`.dat`が存在し、非zero sizeである。

## 10. Job制御

### 10.1 Lockと冪等性

- Bはcurrent user単位のWindows named mutexと`bridge.lock.json`で同時に1 jobだけを実行する。2件目は`E_JOB_BUSY`。
- lock metadataは`bundle_id`、`run_id`、Bridge PID、acquired/heartbeat timestampを持つ。named mutexはBridge crash時にOSが解放する。
- 同一bundleがactiveなら2回目の`run`は新規processを開始せず既存statusを返す。
- 同一bundleがterminalなら再実行しない。再解析は新bundleを作る。
- heartbeatがstaleでBridge PIDも存在しないbundleは`cae-bridge.exe reconcile "<bundle>"`が`E_BRIDGE_CRASHED`でfailedへ確定する。途中artifactから自動resumeしない。

### 10.2 Status契約

`status.cae.json`は少なくとも次を持つ。

```json
{
  "schema_version": "1.0.0",
  "revision": 12,
  "bundle_id": "uuid",
  "run_id": "uuid",
  "state": "meshing",
  "result_kind": null,
  "created_at": "...",
  "updated_at": "...",
  "stage_started_at": "...",
  "heartbeat_at": "...",
  "bridge_pid": 1234,
  "child_pid": 5678,
  "progress": {"fraction": 0.55, "message": "HEXABLOCK"},
  "error": null
}
```

- Bundle WriterがREADY前にrevision 0、state `accepted`を作る。以後Bridgeだけをsingle writerとする。
- Bridgeはrevisionを単調増加させ、一時fileのflush後にatomic replaceする。
- Bridgeは5秒以下の間隔でheartbeatを更新する。Fusionは30秒を既定stale閾値とし、PID確認後に`reconcile`を起動する。値はglobal設定で変更可能とする。
- 各stageのdeadlineはRecipeまたはglobal設定で持ち、超過は`E_STAGE_TIMEOUT`で子process treeを終了する。
- Add-inはstatusをpollする。share violation、rename間のfile不在、parse失敗は短時間retryし、破損JSONをstateとして採用しない。
- Fusionが閉じてもBridgeは継続する。

### 10.3 Cancelとprocess tree

- progress dialogのcancelは`cae-bridge.exe cancel "<bundle>"`を呼ぶ。
- Bridgeはstateを`cancelling`へ遷移し、Windows Job Objectのkill-on-closeでSALOMEとccxを含むchild process treeを終了する。
- stdout/stderr drainを完了できる範囲でflushし、`log_index.json`へcomplete/incompleteを記録して`cancelled`へ遷移する。
- solver完了とcancelが競合した場合、Bridgeのsingle-writer revisionで最初に確定したterminal stateを保持する。既に`succeeded`ならcancelはno-opである。
- cancelまたはfailureでbundleを削除しない。成功時だけ、設定されたretention policyに従って一時作業directoryを整理できる。

## 11. Logと診断artifact

### 11.1 常に保存するfile

```text
logs/
  bridge.log
  salome_stdout.raw.log
  salome_stderr.raw.log
  salome_script.log
  step_import.log
  geom.log
  hexablock.log
  smesh.log
  mesh_validation.json
  face_mapping_report.json
  ccx_stdout.raw.log
  ccx_stderr.raw.log
  command.json
  environment.safe.json
  log_index.json
```

- SALOME/ccxのstdoutとstderrは別thread/taskで同時にbyte streamとしてdrainし、deadlockを防ぐ。
- `*.raw.log`はbyte列を無加工・無切捨てで保存する。raw log自体をredactしない代わりに、child processへsecretを渡さない。
- success/failure/cancelledのすべてで保存する。
- `log_index.json`は各fileのrelative path、SHA-256、size、created/closed timestamp、producer stage、`complete` boolean、終了理由を記録する。
- SALOME起動前に`required_free_bytes = max(configured_min_free_bytes, recipe.estimated_work_bytes * safety_factor)`を満たすか検査し、不足は`E_DISK_SPACE`とする。
- active bundleとfailed/cancelled bundleを自動削除しない。export root quotaを超える場合、retention対象の古いsucceeded bundleだけを削除候補にし、それでも不足ならjobを開始しない。
- log書込み不能は子process treeを停止して`E_LOG_IO`とし、書込み可能なstatus/diagnosticをbest effortで残す。

### 11.2 Error時の追加保持

- SALOME job work directory全体。
- 作成途中のHDF、MED、`mesh.inc`、deck。
- 実行command line。
- secretを除外した安全な環境情報。
- 回収可能な全stdout/stderr。

## 12. Error契約

### 12.1 Error object

```json
{
  "state": "failed",
  "error": {
    "code": "E_FACE_AMBIGUOUS",
    "stage": "matching_faces",
    "message": "FIXED_ENDに同程度の候補面が2つあります",
    "tag": "FIXED_END",
    "timestamp": "2026-07-13T15:30:12+09:00",
    "retryable": false,
    "process": {"name": "SALOME", "pid": 5678, "exit_code": null},
    "native_cause": null,
    "details_files": ["logs/face_mapping_report.json"]
  }
}
```

`tag`、`process`、`native_cause`は該当しない場合JSON `null`とする。`stage`は`bundle_export`、`validating`、`importing`、`matching_faces`、`building_geometry`、`meshing`、`exporting_ccx`、`running_ccx`、`job_control`のenumとする。人向けmessageとは別にcodeを安定契約とする。

### 12.2 Error code

| 分類 | Code |
|---|---|
| tag | E_TAG_INVALID, E_TAG_TOPOLOGY_CHANGED |
| bundle | E_EXPORT_FAILED, E_HASH_MISMATCH, E_SCHEMA_UNSUPPORTED |
| STEP | E_STEP_IMPORT_FAILED, E_UNIT_MISMATCH |
| matching | E_BODY_NOT_FOUND, E_FACE_NOT_FOUND, E_FACE_AMBIGUOUS, E_TAG_MEMBER_COUNT |
| recipe | E_RECIPE_NOT_FOUND, E_TOPOLOGY_CHANGED |
| mesh | E_MESH_FAILED, E_MESH_MIXED_ELEMENTS, E_MESH_QUALITY |
| solver | E_ELEMENT_UNSUPPORTED_CCX, E_CCX_INPUT, E_CCX_SOLVE, E_CCX_NONCONVERGENCE, E_CCX_RESULT_MISSING |
| concurrency | E_JOB_BUSY |
| runtime | E_DISK_SPACE, E_PERMISSION, E_VERSION_MISMATCH, E_PROCESS_START, E_STAGE_TIMEOUT, E_BRIDGE_CRASHED, E_STATUS_IO, E_LOG_IO |

## 13. Securityと再現性

- network接続を必須にしない。
- 管理者権限を必須にしない。
- `mesh_recipe_id`と`analysis_recipe_id`はlocal catalogに登録済みのものだけを受理する。
- manifestが指定するpathを正規化し、bundle/export root外へのtraversalを拒否する。
- SALOMEとccxのconfigured executableを起動前に検査し、versionをstatus/logへ記録する。
- manifestからcommand、Python、raw keyword、任意include pathを実行しない。
- bundle IDをjobの冪等性keyとして扱い、同一bundleへの重複実行を明示する。
- bundle/export rootと全artifactはcurrent userだけが読み書きできるACLで作る。
- child process環境はallowlistで構築し、token、credential、不要なuser environmentを継承しない。`environment.safe.json`にはallowlist項目だけを記録する。

## 14. Test計画と受入れ条件

### 14.1 Unit test

- registry serialize/deserialize、UUID維持、name validation、重複membership。
- token解決、split/merge検出。
- stagingからREADYまでの原子的publish、途中失敗時の非公開。
- JSON schema、SHA-256、path traversal、recipe catalog。
- solid/face score、minimum score、ambiguity margin。
- topology fingerprintとmember count。
- status transition、global lock、cancel。
- deck builder、material一意性、contact validation。
- status atomic replace、revision、heartbeat/stale reconcile、stage timeout、crash後lock解放、cancel/solver完了race。
- raw logのbyte同一性、Unicode、大量stdout/stderr同時drain、kill時flush/incomplete、log index hash、disk/permission/log write failure。
- C3D20R/C3D10 connectivityとS番号mappingの1要素golden fixture。S1-S6/S1-S4を個別にloadし、法線と反力方向を確認する。
- 曲面境界のquadratic projection距離、association欠落、`minimum_scaled_jacobian`境界値。
- corner-nodeのSALOME Scaled Jacobianは正だが中間節点変形で全二次形状関数のdetJが負になるC3D20R/C3D10 fixture。
- `mesh_preview + HEXA27`のconditional schemaと、`prepare_and_run + HEXA27`のccx export拒否。

### 14.2 Integration test

1. 単一brickをC3D20Rでmesh・線形解析する。
2. C3D10対応後、単一solidをC3D10で解析する。
3. `mesh_preview + HEXA27`で`mesh.med`と`salome_study.hdf`を保存し、ccxを起動せずsucceededにする。
4. `prepare_and_run + HEXA27`をmeshing前にE_ELEMENT_UNSUPPORTED_CCXで停止する。
5. 2 bodyのcontact/幾何非線形解析を完了する。
6. 寸法だけを変更したSTEPでtagが追従し再解析できる。
7. tagged faceをsplitしたFusion modelでSTEP前に停止する。
8. SALOME側でface候補が曖昧な場合に停止する。
9. 非正体積、負detJ、空group、material未割当をそれぞれ拒否する。
10. Bridge crash、stale heartbeat、cancel race、disk不足、permission failureを再現し、正しいterminal statusとlogを確認する。

### 14.3 数値oracle

- C3D20R brickとC3D10 solidは、解析解またはversion管理したgolden resultに対し、変位、反力、代表応力、全体平衡残差をRecipe固有の相対/絶対許容差で比較する。
- C3D20RのS1-S6とC3D10のS1-S4を個別にpressure loadし、反力の向きと大きさを比較する。
- 非対称geometryと曲面geometryを含め、node-orderや法線反転が対称性で隠れないfixtureを使う。
- 2 body contactでは外力と反力、contact forceの釣合い、penetration上限、収束step数の許容範囲を検査する。
- 許容差とgolden resultにはSALOME/CalculiX versionを記録し、version変更時は意図的に更新する。

### 14.4 Bの受入れscenario

```text
Fusionで2 body modelへconstraint/load/contact候補tagを付ける
  -> CalculiX解析を1回押す
  -> fresh SALOMEでC3D20R/HEXABLOCK meshを作る
  -> 非線形contact解析が完了する
  -> Fusionに成功が表示される
  -> CAD寸法を変更する
  -> 再度1回押して成功する
  -> tagged faceをsplitする
  -> STEP出力前に停止し、再指定を要求する
```

B受入れ後、同じ契約にC3D10を追加する。HEXA27はSALOME-only previewとして分離し、CalculiXへ直接渡さない。

## 15. 製品版への進化

### 15.1 BからCへの境界

Bを決定論的なexecution kernelとして固定し、Cは次の宣言だけをBへ渡す。

- topology profile。
- semantic group requirement。
- mesh parameter profile。
- `mesh_recipe_id`、`analysis_recipe_id`、`solver_element_type`、`salome_mesh_type`、`run_action`。
- 型付きmaterial/load/contact/step parameter。

CはSALOMEの任意command列や任意Pythonを生成しない。geometry固有のblockingは登録済みModel Recipeに残す。

### 15.2 段階

1. 代表モデル1件でBとC3D20Rを完成する。
2. C3D10を追加する。
3. 必要ならHEXA27 previewと明示的HEXA27-to-C3D20R downgradeを別機能として評価する。
4. 2件目・3件目のモデルを実装する。
5. 重複した宣言だけをTemplate Registryへ抽出する。
6. version、compatibility、migration、test fixtureをtemplate単位で管理する。

## 16. 実装時に固定する詳細

次は設計方針ではなく、実装計画開始時に具体値を決める必要がある。

- Fusion Design内registryの保存APIとschema migration手順。
- `minimum_score`、`ambiguity_margin`、幾何量の絶対/相対tolerance。
- SALOME 9.16.xでのHEXA20/HEXA27/TETRA10 node orderingの実測fixture。
- CalculiX 2.23のsurface ordering fixture。
- HEXABLOCK recipeの最初の対象geometry、`quadratic_projection_tolerance`、scaled Jacobian閾値、`detj_relative_tolerance`。
- 最初のAnalysis Recipeの材料、荷重、接触、stepの具体値。
- process tree terminationとWindows Job Objectの使用方法。
- stage deadline、heartbeat/stale閾値、reconcileのWindows PID確認方法。
- `configured_min_free_bytes`、`estimated_work_bytes`の算定、`safety_factor`、log retention期間とexport root容量上限。ただしerror時のraw log無切捨て要件は変更しない。
- 数値oracleのgolden resultと、変位・反力・応力・contact・平衡残差の許容差。

## 17. 参照資料

- Fusion `BRepFace`: https://help.autodesk.com/cloudhelp/ENU/Fusion-360-API/files/BRepFace.htm
- Fusion `SelectionSet`: https://help.autodesk.com/cloudhelp/ENU/Fusion-360-API/files/SelectionSet.htm
- Fusion Attributes: https://help.autodesk.com/cloudhelp/ENU/Fusion-360-API/files/Attributes_UM.htm
- Fusion `STEPExportOptions.wantTempIds`: https://help.autodesk.com/cloudhelp/ENU/Fusion-360-API/files/STEPExportOptions_wantTempIds.htm
- SALOME Python/batch FAQ: https://www.salome-platform.org/?page_id=428
- SALOME SMESH Copy Mesh: https://docs.salome-platform.org/latest/gui/SMESH/copy_mesh.html
- SALOME HEXABLOCK Python API: https://docs.salome-platform.org/latest/gui/HEXABLOCK/python.html
- SALOME quadratic conversion: https://docs.salome-platform.org/latest/gui/SMESH/convert_to_from_quadratic_mesh.html
- SALOME quadratic conversion TUI (`theForce3d`): https://docs.salome-platform.org/latest/gui/SMESH/tui_modifying_meshes.html
- SALOME adding quadratic elements: https://docs.salome-platform.org/latest/gui/SMESH/adding_quadratic_elements.html
- SALOME connectivity: https://docs.salome-platform.org/latest/gui/SMESH/connectivity.html
- SALOME Scaled Jacobian: https://docs.salome-platform.org/latest/gui/SMESH/scaled_jacobian.html
- CalculiX: https://www.dhondt.de/
- CalculiX 2.23 `*ELEMENT`（C3D27なし）: https://www.dhondt.de/ccx_2.23.pdf#page=491
- CalculiX 2.23 element capability一覧: https://www.dhondt.de/ov_calcu.htm

## 18. 内容同期の規則

- 本MDを仕様内容の正本とする。
- HTML版は説明順、図、要約表現を変えてよいが、規範要件の意味を変えてはならない。
- 両版に2章の要件IDをすべて含める。
- 要件変更時はMDとHTMLを同じchange setで更新し、要件ID集合、version、target version、error code、element type、state、file inventoryの一致を検査する。
