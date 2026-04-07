# 食品包装資材 マーケットインテリジェンス ダッシュボード

中東情勢・物流・ナフサ価格推移・原材料15品目の価格・販売制限情報を一元管理するダッシュボードです。

## 構成

```
packaging-dashboard/
├── index.html                  # メインダッシュボード
├── netlify.toml                # Netlify設定
├── netlify/
│   └── functions/
│       └── claude-proxy.js     # APIキーを隠すプロキシ関数
└── README.md
```

## デプロイ手順（Netlify）

### 1. GitHubにリポジトリを作成してpush

```bash
git init
git add .
git commit -m "initial commit"
git remote add origin https://github.com/YOUR_USERNAME/packaging-dashboard.git
git push -u origin main
```

### 2. Netlifyでデプロイ

1. [netlify.com](https://netlify.com) にログイン
2. "Add new site" → "Import an existing project"
3. GitHubのリポジトリを選択
4. ビルド設定はそのまま（netlify.tomlで自動設定）
5. "Deploy site" をクリック

### 3. APIキーを環境変数に設定

1. Netlifyのダッシュボード → Site settings → Environment variables
2. "Add a variable" をクリック
3. Key: `ANTHROPIC_API_KEY`、Value: あなたのAnthropicのAPIキー
4. "Save" → サイトを再デプロイ（Deploys → Trigger deploy）

### 4. 完成

発行されたURL（例: `https://your-site.netlify.app`）を同僚に共有するだけです。ログイン不要でアクセスできます。

## ローカルで動かす場合

```bash
npm install -g netlify-cli
ANTHROPIC_API_KEY=your_key netlify dev
```

ブラウザで `http://localhost:8888` を開いてください。

## AI分析機能について

「AI分析」タブのボタンを押すと、Netlify Functions経由でClaude APIを呼び出します。APIキーはサーバー側（Netlify Functions）にのみ保持されるため、閲覧者には公開されません。
