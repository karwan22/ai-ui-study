# Open Design インストール手順  
## Dドライブに環境を作成して起動するまで

作成日: 2026-05-06  
環境: Windows / PowerShell  
インストール先: `D:\Open Design\clinic-booking`

---

## 目的

Open Design を Windows 環境でセットアップし、以下のコマンドで起動できる状態にする。

```powershell
corepack pnpm tools-dev
```

---

# 1. Dドライブに作業フォルダを作成する

PowerShell を開き、以下を実行する。

```powershell
mkdir "D:\Open Design"
mkdir "D:\Open Design\clinic-booking"
```

すでにフォルダが存在する場合は、エラーが出ても問題ない。

---

# 2. 作業フォルダが空であることを確認する

```powershell
Get-ChildItem "D:\Open Design\clinic-booking"
```

何も表示されなければ、フォルダは空。

---

# 3. Git が使えるか確認する

```powershell
git --version
```

確認例:

```text
git version 2.52.0.windows.1
```

Git のバージョンが表示されればOK。

---

# 4. Open Design のリポジトリを Clone する

以下を実行する。

```powershell
git clone https://github.com/nexu-io/open-design.git "D:\Open Design\clinic-booking"
```

成功例:

```text
Cloning into 'D:\Open Design\clinic-booking'...
Receiving objects: 100%
Resolving deltas: 100%
```

---

# 5. プロジェクトフォルダへ移動する

```powershell
cd "D:\Open Design\clinic-booking"
```

---

# 6. package.json が存在するか確認する

```powershell
Test-Path .\package.json
```

確認結果:

```text
True
```

`True` と表示されればOK。

---

# 7. プロジェクト内のファイルを確認する

```powershell
dir
```

以下のようなファイルやフォルダがあることを確認する。

```text
apps
packages
tools
package.json
pnpm-lock.yaml
pnpm-workspace.yaml
README.ja-JP.md
```

---

# 8. Node.js のバージョンを確認する

```powershell
node --version
```

確認例:

```text
v24.12.0
```

このプロジェクトでは `node ~24` が必要。

`package.json` 上の指定:

```json
"engines": {
  "node": "~24",
  "pnpm": ">=10.33.2 <11"
}
```

---

# 9. pnpm のバージョンを確認する

```powershell
corepack pnpm --version
```

確認例:

```text
10.33.2
```

`pnpm 10.33.2` 以上、`11` 未満であればOK。

---

# 10. 依存関係をインストールする

プロジェクトフォルダ内で以下を実行する。

```powershell
corepack pnpm install
```

成功例:

```text
Done in 29.1s using pnpm v10.33.2
```

以下のような Warning が表示される場合がある。

```text
Ignored build scripts: electron-winstaller@5.4.0, sharp@0.34.5.
Run "pnpm approve-builds" to pick which dependencies should be allowed to run scripts.
```

今回は致命的なエラーではないため、そのまま進めた。

---

# 11. node_modules が作成されたか確認する

```powershell
Test-Path .\node_modules
Test-Path .\node_modules\.modules.yaml
Test-Path .\node_modules\.bin
Test-Path .\node_modules\esbuild
```

確認結果例:

```text
True
True
True
False
```

補足:

```text
node_modules\esbuild が False でも問題ない場合がある。
pnpm は依存関係を node_modules 直下ではなく、内部の .pnpm 配下に配置することがあるため。
```

---

# 12. package.json の scripts を確認する

```powershell
Get-Content .\package.json
```

確認する箇所:

```json
"scripts": {
  "postinstall": "node ./scripts/postinstall.mjs",
  "tools-dev": "pnpm exec tools-dev",
  "tools-pack": "pnpm exec tools-pack",
  "guard": "tsx ./scripts/guard.ts",
  "sync:community-pets": "node --experimental-strip-types scripts/sync-community-pets.ts",
  "bake:community-pets": "node --experimental-strip-types scripts/bake-community-pets.ts",
  "seed:test-projects": "node --experimental-strip-types scripts/seed-test-projects.ts",
  "typecheck": "pnpm -r --workspace-concurrency=1 --if-present run typecheck && tsc -p scripts/tsconfig.json --noEmit"
}
```

`tools-dev` が定義されていればOK。

---

# 13. Open Design を起動する

以下を実行する。

```powershell
corepack pnpm tools-dev
```

成功結果:

```text
Open Design / tools-dev が起動した。
```

起動後、PowerShell は閉じずにそのままにしておく。

---

# 14. ブラウザで起動URLを開く

PowerShell に以下のような URL が表示される場合がある。

```text
http://127.0.0.1:xxxxx
```

または

```text
http://localhost:xxxxx
```

表示された URL をブラウザで開く。

---

# 成功した構成

```text
インストール先:
D:\Open Design\clinic-booking

Node.js:
v24.12.0

pnpm:
10.33.2

起動コマンド:
corepack pnpm tools-dev
```

---

# 今回成功したポイント

- OneDrive 配下ではなく、Dドライブ直下に環境を作成した
- 日本語を含むパスを避けた
- Node.js v24 系を使用した
- pnpm 10.33.2 を使用した
- `corepack pnpm install` が正常終了した
- `corepack pnpm tools-dev` で Open Design が起動した

---

# 使用したコマンドまとめ

```powershell
mkdir "D:\Open Design"
mkdir "D:\Open Design\clinic-booking"

Get-ChildItem "D:\Open Design\clinic-booking"

git --version

git clone https://github.com/nexu-io/open-design.git "D:\Open Design\clinic-booking"

cd "D:\Open Design\clinic-booking"

Test-Path .\package.json
dir

node --version
corepack pnpm --version

corepack pnpm install

Test-Path .\node_modules
Test-Path .\node_modules\.modules.yaml
Test-Path .\node_modules\.bin
Test-Path .\node_modules\esbuild

Get-Content .\package.json

corepack pnpm tools-dev
```

---

# 補足メモ

以前は OneDrive 同期フォルダや日本語を含むパスの影響で、`pnpm install` 実行時にプロセス異常終了が発生していた。

今回は以下のように Dドライブ直下へ移動して環境を作り直したことで、依存関係のインストールと Open Design の起動に成功した。

```text
D:\Open Design\clinic-booking
```
