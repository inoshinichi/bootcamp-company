# 予備: 古い連携手順（Google Cloud・Azure・Slack Bot）

⚠️ **最初からこの手順を案内しない。** 正は `references/connections.md`（公式の連携＋サーバーに取りに行く道具）。
この手順を使うのは、次のような**どうしても公式の連携が使えない**ときだけ:

- Claude のアカウントではなく APIキーでしかログインできない
- 以前この手順で連携済みで、そのまま使い続けたい受講者（2026-10 より前の受講者）

⚠️ **v1.1.0 からプラグインに同梱の `.mcp.json`（gmail / google-calendar / google-drive / ms-365 / slack）を外した。**
（鍵の無い人まで起動のたびに5つのサーバーが立ち上がろうとして失敗表示が出ていたため。Windows ではそもそも起動していなかった）
この古い手順を使う人だけ、下の「サーバーの登録（秘書が代行）」でその人のパソコンに登録する。

### サーバーの登録（秘書が代行・必要なものだけ）

`<HOME>` は `echo $HOME` の結果（`~` は使えない）。Windows は Git Bash で実行し、`npx` の前に `cmd /c` を付ける。Windows の `<HOME>` は PowerShell の `$HOME`（`C:\Users\…` の形）を使う（Git Bash の `/c/Users/…` の形では動かないことがある・実機では未確認）。

```bash
# Gmail・Google カレンダー・Google ドライブは、この一覧に入れない（公式でない部品のため）。下の「Google 連携（予備）」を見る。
claude mcp add --scope user ms-365 -- npx -y @softeria/ms-365-mcp-server        # Azure のアプリ登録が済んだ人だけ
claude mcp add --scope user slack -- npx -y @modelcontextprotocol/server-slack  # Bot Token がある人だけ
```

登録したら Claude Code を起動し直してもらう（しおりを書き、起動し直したら `/company` と入力してもらう）。

---

## Google 連携（予備）— Google 公式の MCP を使う

⚠️ **通常は使わない。** Gmail・Google カレンダー・Google ドライブは、Claude の「コネクター」のボタンでつなぐ（`connections.md` §2-B）。
このセクションは、**コネクターが使えない人**（APIキーでしかログインできない、など）だけが使う。

### 背景（2026-11-24 の Google の発表）
- AI エージェントが Gmail・Google ドライブ・Google カレンダーなどの Google Workspace のデータに触るときは、REST API を直接呼ぶのではなく、**Google 公式の Workspace MCP サーバー（または Workspace CLI）** を使うことが必須になる。技術的な強制は **2027-02-01** から。（出典: [Google Workspace Updates](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html)）
- そのため、以前この手順書で案内していた**公式でない部品**（`@gongrzhe/server-gmail-autoauth-mcp`・`@cocal/google-calendar-mcp`・`@isaacphi/mcp-gdrive` と、鍵ファイル `~/.gmail-mcp/gcp-oauth.keys.json` を使う方式）は、**もう案内しない**。2027-02-01 以降は使えなくなるおそれがある。
- すでにその方式でつないでいる受講者には、Claude の「コネクター」のボタン（`connections.md` §2-B）への切り替えを案内する。

### Google 公式のサーバー（Google の案内: [Configure the Google Workspace MCP servers](https://developers.google.com/workspace/guides/configure-mcp-servers)・[ツール一覧](https://developers.google.com/workspace/guides/mcp-server-tools)）
| 何を | サーバーの宛先 |
|---|---|
| Gmail | `https://gmailmcp.googleapis.com/mcp/v1` |
| Google ドライブ | `https://drivemcp.googleapis.com/mcp/v1` |
| Google カレンダー | `https://calendarmcp.googleapis.com/mcp/v1` |

### つなぐ手順（人間操作・秘書は1ステップごとに「次に進みますか？」と確認）
1. Google の案内ページ（上の Configure…）を開き、**自分の Google アカウント用**の「Quick setup for personal use」（個人用の簡単設定）で、Google Cloud のプロジェクトと OAuth クライアントを作る。複数人で使う場合は、同じページの「Enable the MCP services」から始める。
2. OAuth クライアントを作るとき、**「Use this client for an AI-powered agent」（AIエージェント用）** を選ぶ（Google の指定。選ばないと、AI エージェントとして扱われない）。
3. 使うサービスの MCP を有効にする（例: `gcloud services enable gmailmcp.googleapis.com drivemcp.googleapis.com calendarmcp.googleapis.com --project=<プロジェクトID>`）。
4. Claude にサーバーの宛先と OAuth クライアントを登録する。**登録の具体的な操作は、Google の案内ページの最新の手順に従う。**
5. 初回のログインで、**自分の Google アカウント**で許可する。

> ⚠️ 上の手順を、このリポジトリの手順書としては実機で通して確かめていない（未検証）。つまずいたら、推測で進めず、Google の案内ページを読み直す。
> ⚠️ 送る・消す・書き換えるは、本人が中身を見て「送って」と言うまでしない（`connections.md` の原則 8 と同じ）。

---

## Microsoft 連携セットアップ（Outlook + Calendar + OneDrive + Teams 一括 / 初回のみ）

ユーザーが「Microsoft 連携セットアップして」「Outlook 使いたい」等と言ったら、ステップバイステップで案内する。
ms-365-mcp-server は Outlook（メール+カレンダー）+ OneDrive + Teams を1つでカバーする統合 MCP。

### Step 1: Azure Portal でアプリ登録（人間操作）
1. [Azure Portal](https://portal.azure.com/) → 「アプリの登録」→ 新規登録
2. 名前: `bootcamp-company-mcp`（任意）
3. サポートされるアカウントの種類: **このディレクトリのアカウントのみ**（個人MS365アカウントなら **個人 Microsoft アカウント**）
4. リダイレクト URI: パブリッククライアント / `http://localhost`

### Step 2: API のアクセス許可を追加（人間操作）
「APIのアクセス許可」→ Microsoft Graph → **委任されたアクセス許可** で以下を追加:
- `Mail.ReadWrite` （Outlook メール）
- `Calendars.ReadWrite` （Outlook カレンダー）
- `Files.ReadWrite` または `Files.ReadWrite.All` （OneDrive）
- `Chat.ReadWrite` （Teams、Q5 で teams 選択時のみ）
- `User.Read` （基本）

### Step 3: 認証設定 → 公開クライアントフロー (人間操作)

「認証」タブで「**パブリッククライアントフローを許可する**」を **はい** に切り替え。

### Step 4: アプリ（クライアント）ID をコピー（人間操作）

「概要」タブからクライアントID（GUID）をコピー。

### Step 5: 環境変数を設定（**秘書が自動で代行可**）

ユーザーがクライアントIDを伝えてくれたら、秘書が以下を Bash で実行:
```bash
mkdir -p ~/.config/ms-365-mcp
cat > ~/.config/ms-365-mcp/.env <<'EOL'
MS365_MCP_CLIENT_ID=<コピーしたクライアントID>
EOL
```

### Step 6: Claude Code 再起動 → ログイン

🔖 **再起動を案内する前に `secretary/_resume.md` にしおりを書く**（「再起動しおりプロトコル」参照）。
再起動後、秘書が ms-365 の `login` ツールを呼ぶ（デバイスコード/ブラウザでMicrosoftログインのURLが出る）→ ログイン後 `verify-login` で確認。
利用可能になったら `_resume.md` を削除してしおりを閉じる。

---

## Slack 連携セットアップ（Bot Token 方式 / 初回のみ）

ユーザーが「Slack 連携セットアップして」と言ったら、以下を案内する。

### Step 1: Slack App を作成（人間操作）
1. [Slack API: Your Apps](https://api.slack.com/apps) → Create New App → From scratch
2. App 名: `bootcamp-company-bot`（任意）

### Step 2: Bot Token Scopes を設定（人間操作）
「OAuth & Permissions」→ Bot Token Scopes で以下を追加:
- `chat:write`
- `channels:read`
- `channels:history`
- `users:read`

### Step 3: ワークスペースにインストール（人間操作）
「Install to Workspace」をクリック → Bot User OAuth Token (`xoxb-...`) をコピー

### Step 4: Team ID を取得（人間操作）
ワークスペースの URL から Team ID を確認、または「Settings & administration → Workspace settings → About Settings」で確認

### Step 5: 環境変数を設定（**受講者が別のターミナルで行う**）

🔴 Bot Token は会話に貼ってもらわない（連携ガイドの大原則4）。秘書は受講者に**別のターミナル**を開いてもらい、次をその人自身に打ってもらう（`<…>` の所は本人がそのターミナルで書き換える）。秘書はできたファイルを開かない:
```bash
mkdir -p ~/.config/slack-mcp
cat > ~/.config/slack-mcp/.env <<'EOL'
SLACK_BOT_TOKEN=<xoxb-で始まるToken>
SLACK_TEAM_ID=<Team ID>
EOL
chmod 600 ~/.config/slack-mcp/.env
```
（Windows の PowerShell でのファイルの作り方は未確認。Windows の人は、まず公式の連携が使えないか確かめる）

### Step 6: Claude Code 再起動 → 利用開始

「#general に投稿して」「DM 送って」など試す。

---

## Google Chat / Chatwork / Teams（Microsoft 連携経由）の補足

- **Teams**: 上記「Microsoft 連携セットアップ」で `Chat.ReadWrite` を追加すれば一緒に使える
- **Google Chat**: 専用 MCP は限定的。Google Workspace API + curl 経由の対応を `secretary/notes/` に書き留めて、必要に応じて手動連携を案内する
- **Chatwork**: API トークンを発行 → ChatWork API を curl/HTTP 経由で呼ぶ簡易連携を案内（フル MCP なし）

