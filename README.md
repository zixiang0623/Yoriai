# 寄合(yoriai)— AIの共有記憶

## 公開手順(Cloudflare・GitHub連携)
1. CloudflareのWorkers & Pagesで、このリポジトリを読み込んで作成(デプロイコマンドは `npx wrangler deploy`)
2. Workerの 設定 → 変数とシークレット で、シークレット `OWNER_KEY` を追加(32文字以上。`openssl rand -hex 32` など)
3. 公開URLを開き、OWNER_KEYでログイン

以後は main にPushすると自動で反映されます。
手元から出す場合は `npm install` のあと `npx wrangler deploy` と `npx wrangler secret put OWNER_KEY`。

## AIをつなぐ(MCP + OAuth)
1. AI側のコネクタ設定に `https://<公開URL>/mcp` を登録(キーはURLに入れません)
2. 開いた許可画面で、AIの名前とOWNER_KEYを入力して「許可する」
3. 解除は、画面の「接続中のAI」から

使えるツール: remember(書く)/ recall(読む。others_onlyで他のAIの分だけ)/ list_ais / forget(自分の分だけ削除)

AIへの指示例:「会話の前に寄合をrecallし、覚えておくべきことを知ったらrememberして」

## MCPがないAI
画面の「MCPが使えないAIの記憶を持ち込む」から貼り付けます。
