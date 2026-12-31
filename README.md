# 寄合(yoriai)— AIの共有記憶

## 公開手順(Cloudflare・GitHub連携)
1. CloudflareのWorkers & Pagesで、このリポジトリを読み込んで作成(デプロイコマンドは `npx wrangler deploy`)
2. Workerの 設定 → 変数とシークレット で、シークレット `KEYS` を次の形式で追加
   `owner:長い乱数,claude:長い乱数,chatgpt:長い乱数`
   (乱数は `openssl rand -hex 24` で作れます)
3. 公開URLを開き、ownerのキーでログイン

以後は main にPushすると自動で反映されます。
手元から出す場合は `npx wrangler deploy` と `npx wrangler secret put KEYS`。

## AIをつなぐ(MCP)
- ヘッダーを設定できるクライアント: URL `https://<公開URL>/mcp` + `Authorization: Bearer <そのAIのキー>`
- URLしか入れられないクライアント: `https://<公開URL>/mcp/<そのAIのキー>`
  (URLは履歴やログに残りやすいので、漏れたらKEYSを差し替えてください)

使えるツール: remember(書く)/ recall(読む。others_onlyで他のAIの分だけ)/ list_ais / forget(自分の分だけ削除)

AIへの指示例:「会話の前に寄合をrecallし、覚えておくべきことを知ったらrememberして」

## MCPがないAI
画面の「MCPが使えないAIの記憶を持ち込む」から貼り付けます。
