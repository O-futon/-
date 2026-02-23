# PLOTTER — スマホアプリとして使う手順

## 方法①：GitHub Pages（無料・推奨）

### 必要なもの
- [GitHub](https://github.com) アカウント（無料）

### 手順

**1. GitHubにサインイン**
https://github.com にアクセスしてアカウント作成（またはログイン）

**2. 新しいリポジトリを作る**
- 右上の「+」→「New repository」
- Repository name: `plotter`（なんでもOK）
- ✅「Public」を選択
- 「Create repository」をクリック

**3. ファイルをアップロード**
- 「uploading an existing file」をクリック
- このフォルダの中のファイルをすべてドラッグ＆ドロップ
  - `index.html`
  - `manifest.json`
  - `sw.js`
  - `icon-192.png`
  - `icon-512.png`
- 「Commit changes」をクリック

**4. GitHub Pages を有効にする**
- リポジトリの「Settings」タブ
- 左メニュー「Pages」
- Source: 「Deploy from a branch」
- Branch: 「main」、フォルダ:「/ (root)」
- 「Save」をクリック

**5. URLが発行される（1〜2分後）**
```
https://あなたのユーザー名.github.io/plotter/
```

**6. Pixel 9 の Chrome でそのURLを開く**
- 右上メニュー（⋮）→「アプリをインストール」または「ホーム画面に追加」
- → ホーム画面にアイコンが追加され、普通のアプリとして起動できる！
- → 2回目以降はオフラインでも動作します

---

## 方法②：APKファイルを作る（Capacitor）

PCとAndroid Studioが必要ですが、Google Play非公開配布でも使えるAPKを作れます。

### 必要なもの
- PC（Windows/Mac/Linux）
- Node.js v18以上
- Android Studio（無料）

### 手順

```bash
# 1. Capacitor プロジェクトを作成
npm install -g @capacitor/cli
mkdir plotter-native && cd plotter-native
npm init -y
npm install @capacitor/core @capacitor/android

# 2. index.html を public/ フォルダに置く
mkdir public
cp /path/to/index.html public/
cp /path/to/manifest.json public/
cp /path/to/sw.js public/
cp /path/to/icon-*.png public/

# 3. capacitor.config.json を作成（下記参照）

# 4. Android プロジェクトを生成
npx cap init PLOTTER jp.example.plotter --web-dir public
npx cap add android

# 5. Android Studio で開く
npx cap open android

# 6. Android Studio で「Build」→「Generate Signed APK」
```

**capacitor.config.json:**
```json
{
  "appId": "jp.example.plotter",
  "appName": "PLOTTER",
  "webDir": "public",
  "server": { "androidScheme": "https" }
}
```

---

## どちらを選ぶか

| | GitHub Pages (PWA) | APK (Capacitor) |
|---|---|---|
| 難易度 | ★☆☆ かんたん | ★★★ むずかしい |
| PC不要 | ✅ | ❌ |
| オフライン | ✅ | ✅ |
| Play Store | ❌ | ✅（別途対応が必要）|
| ホーム画面 | ✅ | ✅ |
| 見た目 | ほぼネイティブ | ネイティブ |

**→ GitHub Pages（PWA）が圧倒的に簡単でおすすめです。**
