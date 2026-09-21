# Web UI

MyComfyUIのWeb UIは、ブラウザから生成Jobを投入し、候補の比較・採否、生成履歴、Workflowを管理する画面です。初回はNode.js、uv、依存パッケージを準備し、Application APIとWeb UIを別々のターミナルで起動します。

## できること

- Project、Scene、Shotを選択し、Canon参照を確認する
- Recipeに沿って画像・音声・動画・音楽・合成Jobを投入する
- Jobの進捗、エラー、取消、再実行を管理する
- 生成候補を比較し、採用・不採用を記録する
- Artifactを種類、採否、ファイル有無、タグで絞り込む
- Workflow、版、実行時スナップショット、関連Recipeを確認する
- AIエージェントの提案を確認し、承認した提案だけを適用する

## システム構成

```mermaid
flowchart LR
    Browser[ブラウザ<br>React + TypeScript] -->|/api| Vite[Vite<br>127.0.0.1:5173]
    Vite -->|REST/JSON| API[Application API<br>FastAPI<br>127.0.0.1:8000]
    API --> DB[(SQLite)]
    API --> Files[Artifactファイル]
    API --> ComfyUI[ComfyUI<br>画像・動画・音楽]
    API --> Voice[voice-runner<br>音声]
    API --> FFmpeg[ffmpeg<br>合成・stub]
    API --> AiMedia[ai-media<br>読取専用]
    API --> Agents[Agent Provider]
```

Web UIはデータベースや生成Backendへ直接アクセスしません。Application APIが設定、永続化、Jobキュー、外部Backendとの接続を担当します。開発時はViteが`/api`を`http://127.0.0.1:8000`へ中継するため、CORS設定は不要です。

## 動作環境

必須:

- Git
- Node.js 24
- uv
- Python 3.12。uvが未導入なら自動取得する

機能ごとに必要:

|機能|追加要件|
|---|---|
|画面表示、Scene/Shot参照、履歴閲覧|なし。ai-media未接続時は同梱fixtureを使う|
|画像・動画・音楽生成|ComfyUI、または内蔵ComfyUI stub|
|音声生成|voice-runner、または内蔵voice stub|
|動画・音声・BGMの合成|`ffmpeg`と`ffprobe`|
|内蔵ComfyUI stub|`ffmpeg`。確認用画像の生成に使う|
|AIエージェント提案|選択したProviderのCLIまたはAPI|

## 初回セットアップ

管理者権限ではなく、通常ユーザーのターミナルで実行します。

### WSL・Linux

```bash
git clone https://github.com/Sylphy0052/MyComfyUI.git
cd MyComfyUI
npm ci
uv sync --locked --project apps/api
```

### Windows PowerShell

```powershell
git clone https://github.com/Sylphy0052/MyComfyUI.git C:\work\MyComfyUI
Set-Location C:\work\MyComfyUI
npm.cmd ci
uv sync --locked --project apps/api
```

PowerShellの実行ポリシーで`npm.ps1`が拒否される場合は、設定を変更せず`npm.cmd`を使います。

## 起動

リポジトリ直下で2つのターミナルを開きます。初回起動時にApplication APIがAlembic migrationを自動適用し、SQLiteと既定Recipeを準備します。

### 1.Application API

WSL・Linux:

```bash
npm run api:dev
```

Windows PowerShell:

```powershell
npm.cmd run api:dev
```

疎通確認:

```bash
curl http://127.0.0.1:8000/api/v1/health
```

Windows PowerShellでは次でも確認できます。

```powershell
Invoke-RestMethod http://127.0.0.1:8000/api/v1/health
```

`{"status":"ok"}`が返ればApplication APIは起動しています。OpenAPI画面は`http://127.0.0.1:8000/docs`です。

### 2.Web UI

別のターミナルを開きます。

WSL・Linux:

```bash
npm run dev
```

Windows PowerShell:

```powershell
npm.cmd run dev
```

ブラウザで`http://127.0.0.1:5173/`を開きます。

終了するときは、両方のターミナルで`Ctrl+C`を押します。

## 基本的な使い方

### 画像を生成する

1. 上部の「生成」を開く。
2. 左側でProject、Scene、Shotを選ぶ。
3. Recipeを選び、プロンプト、除外要素、サイズ、ステップ数、CFG、seedなどを入力する。
4. 投入前プレビューで対象Shot、Canon参照、Recipe、入力値を確認する。
5. 生成Jobを投入する。
6. 「キュー」で進捗を確認する。画面は2秒ごとに状態を更新する。
7. 候補が生成されたら比較し、「採用」または「不採用」を記録する。

`seed`に`-1`を指定すると自動採番します。入力項目は選択したRecipeのschemaから生成されるため、Recipeによって異なります。

### 失敗したJobを扱う

キューにはエラーコード、失敗stage、再試行可否が表示されます。再試行可能なJobは再投入できます。Canonが更新されている場合は、元のManifestを使うExact Replayと、現在のCanonで作り直すRegenerateを使い分けます。

### 音声・動画・音楽・合成を生成する

生成画面の各パネルからRecipeと入力を選んで投入します。

- 音声はvoice-runnerへ送信し、読み検証結果も記録する
- 動画と音楽はComfyUIへ送信する
- 合成は採用済みの動画・台詞・BGMを選び、ffmpegで1つの動画にする

実Backendを用意せず画面からJob完了まで確認する場合は、[内蔵stub](#backendを使わずに動作確認する)を使います。

### 資産ブラウザを使う

上部の「資産ブラウザ」を開きます。Scene、Shot、種類、採否、ファイル有無、タグでArtifactを絞り込めます。各Artifactから生成元Job、親子関係、派生先を確認でき、タグの追加・削除も行えます。

### Workflowを確認する

上部の「Workflow」を開きます。登録済みWorkflow、版、実行時スナップショット、関連Recipeを確認できます。過去Jobは実行時のWorkflow版を保持するため、現在の版が更新されても履歴を追跡できます。

### AIエージェントの提案を適用する

生成画面のAgentパネルでProviderを選び、提案を作成します。提案は自動適用されません。差分と対象を確認し、承認した提案だけを適用します。却下した提案と承認・適用履歴も保存されます。

## 設定

設定は環境変数またはリポジトリ直下の`.env`から読みます。既定値で画面を確認するだけなら`.env`は不要です。設定を変更するときは次のように作成します。

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

主な設定:

|変数|既定値|用途|
|---|---|---|
|`MYCOMFYUI_DATA_ROOT`|OS標準の利用者データ領域|SQLite、Artifact、作業ファイルの保存先|
|`MYCOMFYUI_COMFYUI_BASE_URL`|`http://127.0.0.1:8188`|ComfyUIの接続先|
|`MYCOMFYUI_AIMEDIA_BASE_URL`|未設定|ai-media参照API。未設定時は同梱fixture|
|`MYCOMFYUI_VOICE_RUNNER_BASE_URL`|`http://127.0.0.1:8770`|voice-runnerの接続先|
|`MYCOMFYUI_COMFYUI_STUB`|`false`|内蔵ComfyUI stubを使う|
|`MYCOMFYUI_VOICE_STUB`|`false`|内蔵voice stubを使う|
|`MYCOMFYUI_FFMPEG_PATH`|`ffmpeg`|ffmpegのコマンド名または絶対パス|
|`MYCOMFYUI_FFPROBE_PATH`|`ffprobe`|ffprobeのコマンド名または絶対パス|

APIキーなどの秘密情報は`.env`、データベース、ログへ保存しない運用です。Agent Providerは各CLIの既存認証を利用します。

### Backendを使わずに動作確認する

`ffmpeg`と`ffprobe`をPATHへ追加したうえで、Application APIを次の環境変数付きで起動します。

WSL・Linux:

```bash
MYCOMFYUI_COMFYUI_STUB=true MYCOMFYUI_VOICE_STUB=true npm run api:dev
```

Windows PowerShell:

```powershell
$env:MYCOMFYUI_COMFYUI_STUB = "true"
$env:MYCOMFYUI_VOICE_STUB = "true"
npm.cmd run api:dev
```

この設定は開発用です。実際の品質やBackend固有のWorkflowは検証できません。

### Remote GPUを使う

Application APIとWeb UIは手元PCの`127.0.0.1`で動かしたまま、`.env`の接続先だけをRemote PCへ向けます。

```dotenv
MYCOMFYUI_COMFYUI_BASE_URL=http://<remote>:8188
MYCOMFYUI_COMFYUI_TIMEOUT_SECONDS=900
MYCOMFYUI_VOICE_RUNNER_BASE_URL=http://<remote>:8770
```

Remote PC側の構築は[Remote GPUホストの準備](https://github.com/Sylphy0052/MyComfyUI/blob/main/docs/operations/remote-gpu-host.md)を参照してください。

## データ保存先

既定の保存先:

- WSL・Linux: `~/.local/share/MyComfyUI`
- Windows: `%LOCALAPPDATA%\MyComfyUI`

主な内容:

|パス|内容|
|---|---|
|`db/mycomfyui.sqlite3`|Job、Manifest、Recipe、Workflow、採否、承認履歴|
|`artifacts/`|生成物と取り込んだ素材|
|`tmp/agent/`|Agent提案の一時作業領域|

WSLとWindowsは別の利用者データ領域を使います。同じリポジトリを両方から起動しても履歴は自動共有されません。保存先を変える場合は`MYCOMFYUI_DATA_ROOT`を設定します。

## ディレクトリ構成

|パス|役割|
|---|---|
|`apps/web/`|React 19、TypeScript、Viteで構成したWeb UI|
|`apps/web/src/api/`|Application APIクライアントとOpenAPI生成型|
|`apps/web/src/components/`|生成、資産、Workflowなどの画面部品|
|`apps/api/`|FastAPIで構成したApplication API|
|`apps/api/migrations/`|Alembic migration|
|`contracts/openapi/openapi.json`|REST契約のスナップショット|
|`contracts/ai-media/`|ai-media参照契約|
|`docs/adr/`|構成と設計判断|

REST契約の正本はFastAPIが生成するOpenAPIです。契約変更時は`npm run contracts`を実行し、OpenAPIスナップショットと`apps/web/src/api/schema.d.ts`を更新します。生成された`schema.d.ts`は直接編集しません。

## セキュリティ上の注意

Application APIは認証を持ちません。Web UIとApplication APIは`127.0.0.1`だけで待ち受け、`0.0.0.0`へ変更したり、ポートをLANやインターネットへ公開したりしないでください。Remote GPU構成でも公開するのは生成Backend側だけで、Application APIの待受範囲は変更しません。

## トラブル対応

### 画面が開かない

- Web UIを起動したターミナルに`http://127.0.0.1:5173/`が表示されているか確認する
- 5173番ポートを使う別プロセスを終了し、`npm run dev`を再実行する
- Windowsでは`npm`ではなく`npm.cmd`を使う

### SceneやShotを読み込めない

- `http://127.0.0.1:8000/api/v1/health`が`{"status":"ok"}`を返すか確認する
- Application APIのエラーを確認する
- `MYCOMFYUI_AIMEDIA_BASE_URL`を設定している場合は接続先を確認する。未設定なら同梱fixtureが表示される

### `BACKEND_DISCONNECTED`が表示される

エラーの`stage`と接続先を確認します。

- `http://...:8188`: ComfyUIが起動しているか、URLとFirewallを確認する
- `http://...:8770`: voice-runnerが起動しているか確認する
- `stub://comfyui`: `ffmpeg -version`を実行し、ffmpegがPATHから見えるか確認する

設定を変えた後はApplication APIを再起動します。

### `npm.ps1`を実行できない

PowerShellの実行ポリシーによるものです。`npm.cmd ci`、`npm.cmd run api:dev`、`npm.cmd run dev`のように`npm.cmd`を使います。

### 履歴が別環境と一致しない

WSLとWindowsは既定の`data_root`が異なります。意図した環境で起動しているか、`MYCOMFYUI_DATA_ROOT`を設定していないか確認します。同じSQLiteをWSLとWindowsから同時に開く運用は避けてください。

### 詳細なAPIエラーを確認したい

Application APIを起動したターミナルと、ブラウザの開発者ツールにあるNetworkタブを確認します。API仕様と手動実行は`http://127.0.0.1:8000/docs`から確認できます。
