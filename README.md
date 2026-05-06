# hpai-tools

HighProfit AI client tools hosting — deployed via Cloudflare Pages at `tools.highprofitai.com`.

## Structure

```
/estimate/
  /reno-greenscapes/     → tools.highprofitai.com/estimate/reno-greenscapes
  /client-name/          → tools.highprofitai.com/estimate/client-name
```

## Adding a New Client

1. Create a new folder under `/estimate/` named with the client's slug (e.g., `sparks-plumbing`)
2. Add their customized `index.html` calculator file inside that folder
3. Commit and push to `main` — Cloudflare Pages deploys automatically within ~60 seconds
4. Client's calculator is live at: `https://tools.highprofitai.com/estimate/sparks-plumbing`

## Embed Code (for client's website)

```html
<iframe 
  src="https://tools.highprofitai.com/estimate/client-name" 
  width="100%" 
  height="700" 
  frameborder="0" 
  style="border:none; border-radius:12px;">
</iframe>
```
