# Free Overseas Platforms for AI API Relay

Date checked: 2026-03-15

## Use Case

Target scenario:

- Host a website
- Store upstream AI API configuration as secrets
- Relay requests to providers such as OpenAI, DeepSeek, OpenRouter, or similar services
- Support streaming output when the upstream model returns SSE or chunked responses

## Short Conclusion

Best fit:

1. Cloudflare Pages + Workers
2. Cloudflare Pages + Workers + AI Gateway
3. Koyeb
4. Deno Deploy

Platforms that can work but are weaker for this use case:

- Render
- Vercel
- Google Cloud Run
- Oracle Cloud Always Free

Platforms that are not truly permanent free for this use case:

- Railway
- Firebase App Hosting

## Ranking

| Platform | Free tier status | Streaming/API relay fit | Notes |
| --- | --- | --- | --- |
| Cloudflare Pages + Workers | Strong free tier | Very good | Best balance for static site + edge proxy |
| Cloudflare AI Gateway | Core features free | Very good | Strong when used as an LLM gateway layer |
| Koyeb | Small but usable free instance | Good | Better if a long-running Node or Python service is needed |
| Deno Deploy | Real monthly free quota | Good | Simple TS/JS server deployment, good for lightweight relay |
| Render | Free but sleep limits apply | Medium | Can work, but cold starts and policy limits hurt reliability |
| Vercel | Hobby plan available | Medium | Better than Netlify for streaming, but still not my first choice |
| Google Cloud Run | Technically strong | Medium | Usually requires billing setup even with free tier |
| Oracle Cloud Always Free | Strong if VPS is needed | Medium | Most flexible, but you must operate the server yourself |
| Railway | Trial-oriented | Low | No longer a simple always-free choice |
| Firebase App Hosting | Not fully free | Low | Requires paid billing plan |

## Platform Notes

### 1. Cloudflare Pages + Workers

Why it stands out:

- Static pages are a natural fit for a frontend site
- Workers are suitable for small proxy logic and secret-based upstream API calls
- Workers support stream handling through web streams APIs
- The free Worker plan is suitable for moderate hobby or early-stage usage

Why it is the best default:

- Cleaner platform split between frontend hosting and backend relay
- Better fit than Netlify when the main problem is unstable streaming or connection behavior
- Good path to add rate limiting, caching, or gateway logic later

Official links:

- https://developers.cloudflare.com/workers/platform/limits/
- https://developers.cloudflare.com/pages/functions/pricing/
- https://developers.cloudflare.com/workers/runtime-apis/streams/

### 2. Cloudflare AI Gateway

Why it is relevant:

- Designed for AI traffic routing rather than generic site hosting
- Supports a bring-your-own-key model for upstream providers
- Good option when the backend is mostly an LLM request gateway rather than a traditional app server

Best use:

- Pair it with Pages + Workers rather than using it alone

Official links:

- https://developers.cloudflare.com/ai-gateway/reference/pricing/
- https://developers.cloudflare.com/ai-gateway/get-started/
- https://developers.cloudflare.com/ai-gateway/configuration/bring-your-own-keys/

### 3. Koyeb

Why it is strong:

- More like a real backend host than a frontend-first platform
- Better for persistent Node or Python apps than edge-function-only platforms
- Useful if the relay needs custom middleware, retries, or a more traditional server stack

Main tradeoff:

- The free instance is small, so it is a relay host, not a compute host

Official links:

- https://www.koyeb.com/docs/reference/services
- https://www.koyeb.com/docs/reference/instances
- https://www.koyeb.com/docs/faqs/pricing

### 4. Deno Deploy

Why it is good:

- Real free monthly quota
- Good fit for lightweight JavaScript or TypeScript backends
- Standards-based runtime makes it straightforward to forward streaming responses

Main tradeoff:

- Quotas are monthly and limited, so this is not the best choice for traffic spikes

Official links:

- https://deno.com/deploy/pricing
- https://docs.deno.com/deploy/reference/domains/
- https://docs.deno.com/runtime/fundamentals/http_server/

### 5. Render

Why it is not a first choice:

- Free web services sleep after inactivity
- Reliability is weaker if the service must feel always-on
- Render explicitly warns that abnormal external traffic patterns can lead to suspension on the free plan

Official links:

- https://render.com/docs/free
- https://render.com/docs/web-services

### 6. Vercel

Why it is only a backup option:

- It supports streaming better than Netlify in many cases
- But the hobby plan is more oriented toward personal projects than stable relay infrastructure
- Limits and commercial-use boundaries make it a weaker default than Cloudflare Workers

Official links:

- https://vercel.com/docs/plans/hobby
- https://vercel.com/docs/functions/limitations/
- https://vercel.com/docs/functions/streaming-functions

### 7. Google Cloud Run

Why it is technically strong:

- Strong runtime model for containerized backends
- Good support for long-lived HTTP connections and WebSockets

Why it is not a pure free recommendation:

- In practice, this path usually requires billing account setup even when free-tier usage exists

Official links:

- https://cloud.google.com/run/pricing?hl=en
- https://docs.cloud.google.com/run/docs/triggering/websockets
- https://docs.cloud.google.com/free/docs/free-cloud-features

### 8. Oracle Cloud Always Free

Why it is useful:

- Best free option if the goal is a real VPS
- Suitable for self-managed Nginx reverse proxy plus a Node or Python API relay

Why it is not the easiest:

- Full server maintenance is on the user
- Setup complexity is much higher than Cloudflare or Deno

Official links:

- https://docs.oracle.com/iaas/Content/FreeTier/resourceref.htm
- https://www.oracle.com/cloud/free/

### 9. Railway

Why it is excluded:

- It is closer to a free trial than a dependable permanent free tier

Official link:

- https://docs.railway.com/pricing/free-trial

### 10. Firebase App Hosting

Why it is excluded:

- It requires paid billing configuration rather than a simple permanent free setup

Official link:

- https://firebase.google.com/docs/app-hosting/costs

## Final Recommendation

If the goal is "a free, stable, foreign platform that can host a site and relay AI APIs with streaming", use this order:

1. Cloudflare Pages + Workers
2. Cloudflare Pages + Workers + AI Gateway
3. Koyeb
4. Deno Deploy

If the goal changes from "proxy" to "full traditional backend", re-evaluate Koyeb, Cloud Run, and Oracle Cloud first.
