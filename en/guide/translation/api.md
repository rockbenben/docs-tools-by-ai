> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Translation API Guide

The tool integrates both classic translation APIs and LLM endpoints, so you can pick whichever fits your text type, budget, and privacy needs. The exact rosters and counts are in the two sections below (generated from the app's own provider catalog, so they stay in sync).

## Which API should I pick?

| Use case                                                  | Recommended                                                             | Why                                                                                       |
| --------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| First-time user, no API key                               | **GTX (Free)**                                                          | Free, zero-config — the default                                                           |
| GTX won't connect, still want free                        | **Edge (Free)** or **DeepLX (Free)**                                    | Also zero-config — just a different route                                                 |
| Subtitles, UI strings, lots of short sentences            | **GTX Free** or **Qwen-MT Flash**                                       | Batched chunks, cheap                                                                     |
| Long text, business / literature                          | **DeepL**                                                               | Best overall quality and flow                                                             |
| **Entry-level AI translation / budget-conscious LLM use** | **DeepSeek**                                                            | Best price/value LLM — strong CN/EN quality at a fraction of Claude / GPT per-token cost  |
| Chinese ↔ English, reliability                            | **DeepSeek** / **Qwen-MT Plus**                                         | Direct access from mainland CN, great CN/EN quality                                       |
| Technical docs needing consistent terminology             | **DeepSeek** (best value) / **Claude** (premium) / **GPT** / **Gemini** | LLMs let you control style via custom prompts                                             |
| Privacy-sensitive, local-only                             | **TranslateGemma**                                                      | Self-hosted, free, purpose-built translation model                                        |
| Low-resource languages (Wolof, Bhojpuri, etc.)            | **DeepL**                                                               | Covers many low-resource languages reliably (e.g. wo / an / gn that Google doesn't carry) |

For detailed comparisons and how to get API keys, keep reading ↓

## Classic Translation APIs

| API              | Quality | Stability | Best for                                        | Free tier                                 |
| :--------------- | :------ | :-------- | :---------------------------------------------- | :---------------------------------------- |
| DeepL            | ★★★★★   | ★★★★☆     | Long text, business / literature                | Free tier (see provider site)             |
| DeepLX (Free)    | ★★★★☆   | ★★★☆☆     | Free DeepL fallback, zero config                | Public instances, stability varies        |
| Google Translate | ★★★★☆   | ★★★★★     | UI strings, short sentences                     | Free tier (see provider site)             |
| Azure Translate  | ★★★★☆   | ★★★★★     | Broad language coverage                         | Free tier (see provider site)             |
| Qwen-MT          | ★★★★★   | ★★★★★     | CN/EN translation, domain-tuned                 | Pay-per-token                             |
| TranslateGemma   | ★★★★☆   | ★★★★☆     | Local translation, privacy-first                | Free (self-hosted)                        |
| MiLMMT           | ★★★★☆   | ★★★★☆     | Local translation, 47 languages incl. Cantonese | Free (self-hosted)                        |
| GTX API (Free)   | ★★★☆☆   | ★★★★☆     | General text, zero-config default               | Shared service, auto-slows when throttled |
| Edge API (Free)  | ★★★★☆   | ★★★★☆     | Free GTX backup, different route                | Shared service, auto-slows when throttled |

Notes:

- **DeepL** can't be called directly from the browser — the tool routes through a built-in proxy (`https://api-translate.aishort.top/api/deepl`) by default. If you have your own proxy, fill in a custom API URL under **Translation service settings**.
- **Qwen-MT** is Alibaba Cloud's translation-specialized model. See [Qwen-MT essentials](#qwen-mt-essentials) below.
- **TranslateGemma** is Google's open-source translation-specialized Gemma model. You'll need to run it locally with LM Studio / llama.cpp / koboldcpp (**not Ollama** — see below) — see [Local Model Setup](#local-model-setup).
- **MiLMMT** (shipped as the MiLMMT-46 weights) is Xiaomi's open-source translation model (also Gemma3-derived) — fewer languages, but it covers Cantonese. Also runs locally; see [MiLMMT](#milmmt).
- **GTX API (Free) / Edge API (Free)** are both zero-config free machine translation that back each other up — if one can't connect, switch to the other. See [Free machine translation essentials](#free-machine-translation-essentials) below.

For more reliable service, apply for a commercial API key — see the [API application guide](https://ttime.timerecord.cn/service/translate/google.html).

## Large Language Models (LLMs)


27 LLM endpoints are supported, in two groups:

- **Direct vendors (16)**: DeepSeek, OpenAI, Claude, Gemini, Qwen AI Platform, Kimi (Moonshot), Doubao (Volcengine), Xiaomi MiMo, Zhipu GLM, MiniMax, StepFun (阶跃星辰), Baidu ERNIE (Qianfan), Mistral, xAI (Grok), Cohere, YandexGPT (AI Studio)
- **Aggregators & self-hosted (11)**: OpenRouter, Alibaba Bailian, TokenHub (Tencent), SiliconFlow, OpenCode Console, OpenCode Go, Groq, Cerebras, Nvidia NIM, Azure OpenAI, plus **Custom (OpenAI-compatible)**

The **Custom (OpenAI-compatible)** entry at the end is the catch-all: any OpenAI-protocol third-party aggregator, relay, or local runtime can be configured there, with quick-pick URLs listed right above the field (see [Custom Third-Party APIs](#custom-third-party-apis) and [Local Model Setup](#local-model-setup)).

LLMs work best for:

- Literature and technical documentation that needs deeper understanding
- Multilingual content where consistent terminology matters
- Custom prompts to control translation style

Key parameters:

- **Model**: pick from the dropdown or type your own. Each dropdown row shows the friendly name above the real SKU, and the provider's default model carries a `default` tag; a SKU too new to be listed can simply be typed in. For Azure OpenAI, enter the deployment name — the tool speaks the **v1 GA** API: put your resource root in the URL field and the tool appends the fixed `/openai/v1` suffix, so there is no `apiVersion` field to fill anymore.
- **Temperature**: shown only where the selected service and model support it. Try lower values for technical text and higher values for creative text. Models with fixed temperature omit this parameter.
- **Thinking effort**: shown only for verified model IDs and official endpoints. Choices are saved per model, with buttons for short sets and a dropdown for longer sets. **Auto** omits dedicated thinking parameters and leaves the server default; **Off** appears only when disabling thinking is supported. **Min/Low** still reasons and may incur thinking charges. Trust the current control for other levels. Unverified manual model IDs and custom endpoints do not get guessed thinking parameters.

### Provider-Specific Notes

- **TokenHub (Tencent)**: Tencent Hunyuan has moved to TokenHub, which resells DeepSeek / GLM / Kimi / MiniMax / MiMo alongside Hunyuan models. ⚠ **An API key alone is not enough** — each model must first be enabled on the console's "Online Inference" page (free trial or pay-as-you-go), otherwise every call returns 400 `401006` ("service ID does not exist"). The official endpoint only sends CORS headers on successful responses and answers every preflight with 405, so direct browser calls always fail and **API relay is ON by default**.
- **OpenCode Console** (formerly OpenCode Zen): an aggregator whose `(free)`-suffixed SKUs cost nothing to use — an account with billing details on file is required, but there is no prepayment. The upstream sends no CORS headers and answers preflights with a 404 page, so **API relay is ON by default** here too.
- **OpenCode Go**: uses separate subscription model availability and billing from Console. The current Chat API bases are `/inference/go/openai/v1` and `/inference/openai/v1` respectively; older Zen URLs remain compatible. Check [Go plans and limits](https://opencode.ai/docs/console/go/) for current workspace entitlements. The API relay is enabled by default.
- **Cerebras**: a high-throughput inference service that can be useful for frequent short translation requests. Check [official pricing](https://www.cerebras.ai/pricing) and eligibility for current credits before using it; do not assume a free tier.
- **YandexGPT (AI Studio)**: needs a **Folder ID** in addition to the API key (grab it from the folders page in the Yandex AI Studio console). For the model field, enter a SKU name (e.g. `yandexgpt-5.1`; Alice AI, Qwen3 and DeepSeek SKUs are also offered) or paste a full `gpt://<folder_id>/<model>/latest` URI. Yandex's API sends no CORS headers, so **API relay is ON by default** (the switch stays user-controllable, and you can point the URL at your own relay instead).
- **Removed from the service list**: GitHub Models (retired by GitHub), Perplexity Sonar (chat/completions shut down), the old Tencent Hunyuan endpoint (migrated to TokenHub), and Atlas Cloud. **LiteLLM** is no longer a separate entry — it is now a URL quick-pick under Custom (OpenAI-compatible); see [Self-hosted gateways and third-party inference platforms](#self-hosted-gateways-and-third-party-inference-platforms).

### Regional Endpoint Switcher

Choose providers by model catalog and product role: Alibaba Bailian aggregates multiple model vendors, while Qwen AI Platform concentrates on Qwen models. They have separate entries. Regional or billing endpoints sharing the same model catalog stay under one provider. The docs and API key links follow the selected endpoint where needed; switching endpoints does not automatically change your credentials.

| Provider           | Endpoints and official documentation                                                                                                                                                                        |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Alibaba Bailian    | [Multi-vendor Chat API](https://help.aliyun.com/model-studio/qwen-api-via-openai-chat-completions): Mainland CN / International / US / Hong Kong, plus verified workspace regions                           |
| Qwen AI Platform   | [Qwen Chat API](https://platform.qianwenai.com/docs/api-reference/chat/openai-chat): Beijing, Singapore, Hong Kong, US, Germany and Japan; [its own API keys](https://platform.qianwenai.com/home/api-keys) |
| Qwen-MT            | [Bailian machine translation](https://help.aliyun.com/model-studio/machine-translation), separate translation protocol                                                                                      |
| Zhipu GLM          | [BigModel China](https://docs.bigmodel.cn/cn/guide/start/model-overview) / [Z.ai International](https://docs.z.ai/guides/overview/quick-start)                                                              |
| Kimi (Moonshot)    | [Mainland CN](https://platform.kimi.com/docs/get-api-key) / [International](https://platform.kimi.ai/docs/get-your-api-key)                                                                                 |
| MiniMax            | [Mainland CN](https://platform.minimax.cn/docs/api-reference/api-overview) / [International](https://platform.minimax.io/docs/api-reference/api-overview)                                                   |
| TokenHub (Tencent) | Mainland CN / International                                                                                                                                                                                 |
| Xiaomi MiMo        | [Pay-as-you-go API](https://mimo.mi.com/docs/api/chat/openai-api) / Token Plan (CN, Singapore, Europe)                                                                                                      |

The old Bailian service ID has changed to `bailian`, while Qwen AI Platform uses `qwenPlatform`. Older Bailian settings are not migrated automatically: reselect the service and check the endpoint and key. Existing Kimi, Zhipu, MiniMax and MiMo IDs remain unchanged. MiMo Token Plan, Bailian Token Plan and Volcengine Coding Plan are restricted subscription products, not intended for general batch translation. Review the [MiMo subscription restrictions](https://mimo.mi.com/docs/tokenplan/subscription), [Bailian usage policy](https://help.aliyun.com/en/model-studio/token-plan-permissions-and-usage), and [Volcengine plan rules](https://docs.volcengine.com/docs/ark/coding-plan-personal-plan-overview?lang=zh); choose metered API access for general translation.

### URL Auto-Completion

Claude and every OpenAI-protocol provider (including Custom, TranslateGemma, MiLMMT, Alibaba Bailian / Qwen AI Platform / Qwen-MT, Nvidia, and YandexGPT) complete the URL to its full path the moment focus leaves the field; for the rest, a custom URL is normalized automatically before each request is sent. Paste `http://host:port` or `http://host:port/v1` and the tool fills in the rest — the classic "missing `/v1/chat/completions` → connection failure" mistake can't happen.

The **API docs** link next to the service name in the settings drawer follows **the endpoint currently selected**: switch MiniMax between mainland and international endpoints and both the docs and API key link follow the selected region. With a manually entered custom URL it's hidden, so you're never sent to docs that don't match what you're calling.

## Free machine translation essentials

The tool ships **three zero-config free machine-translation services** — **GTX (Free)**, **Edge (Free)**, and **DeepLX (Free)**. None need an API key; they call the official endpoints directly from your browser and your text never touches this tool's servers. They take **different routes**, so they back each other up: if one can't connect, just switch to another in the dropdown — no key required. GTX is the default.

| Service       | Backend                                             | Default gateway                                                               |
| ------------- | --------------------------------------------------- | ----------------------------------------------------------------------------- |
| GTX (Free)    | Google Translate                                    | `translate-pa.googleapis.com` (same gateway as Google's web-translate widget) |
| Edge (Free)   | Microsoft Edge's built-in translator (Azure engine) | `edge.microsoft.com` free token                                               |
| DeepLX (Free) | Community DeepLX public endpoint                    | Built-in public address                                                       |

### GTX gateway is switchable

GTX defaults to `translate-pa.googleapis.com` (the gateway behind Google's web-translate widget — CORS-correct, good availability). Quick-switch chips sit above the URL field:

- **translate-pa (default)**: recommended, works in most network environments
- **Legacy gtx**: the old `translate.googleapis.com/translate_a` endpoint. Google has tightened anti-abuse on it (many IPs get redirected to a captcha page, which the browser reports as CORS), but the block is IP-reputation-based and some regions/networks still pass — kept as a fallback
- **Self-hosted mirror**: paste your own mirror URL (e.g. a Cloudflare Worker); the tool auto-detects the protocol from the address shape

### Rate limits and automatic slowdown

The shared free endpoints are rate-limited per user. GTX now translates in **batched chunks** — many lines packed into \~5000-character blocks, one request per block — so request volume drops sharply versus line-by-line, and everyday use rarely triggers throttling. Huge bursts can still hit limits; the tool handles it automatically:

- When throttled it **pauses all requests** to the service and resumes on its own shortly after, showing "Rate limited — pausing briefly, will retry automatically"
- Translation slows down but keeps going; in most cases no action is needed
- If the failure panel keeps showing rate-limit messages: wait a few minutes and hit "Retry failed lines" (the cache skips completed lines), switch to the **Edge (Free)** / **DeepLX (Free)** backups, or move long batch jobs to a keyed service like DeepL / Qwen-MT / DeepSeek

Can't connect, or seeing CORS errors in the console? First **switch the gateway or try Edge (Free)** — that fixes most cases in one step. Still failing? Check your network environment (mainland China blocking, corporate network interception, browser extensions) — see [FAQ → GTX Free cannot connect](/en/guide/translation/faq.md#gtx-free-cannot-connect-or-shows-cors-errors) for the checklist.

## Qwen-MT Essentials

Qwen-MT is a machine translation service (not a general LLM). It has no system-prompt concept and works purely with source/target language codes — so the Prompt settings don't apply.

### Picking a Model

The **Model** field offers a dropdown, and you can also type a SKU yourself:

| Model           | Characteristics                          | Best for                                        |
| :-------------- | :--------------------------------------- | :---------------------------------------------- |
| `qwen-mt-plus`  | Highest quality, slower, premium pricing | Literature, legal, medical translation          |
| `qwen-mt-flash` | Fastest and cheapest (**default**)       | Subtitles, UI strings, large short-text volumes |
| `qwen-mt-lite`  | A cheaper lightweight tier               | High-volume jobs where quality matters less     |

> The older `qwen-mt-turbo` has been deprecated by Alibaba Cloud and is no longer listed.

### Domain Hint

The `domains` field tells the model what industry the text is from, so terminology lands closer to the field. Important: **write a short English description**, not a keyword list. Alibaba's official example:

```text
The sentence is from Ali Cloud IT domain. It mainly involves computer-related
software development and usage methods, including many terms related to computer
software and hardware. Pay attention to professional troubleshooting terminologies
and sentence patterns when translating. Translate into this IT domain style.
```

Leave empty if you don't need it.

### Native Glossary Channel

Qwen-MT is one of the few MT services with **native glossary support**: with the [Glossary](/en/guide/translation/info.md#glossary) enabled, matched terms are sent through the official `translation_options.terms` parameter and applied by the model itself — more reliable than prompt injection.

### Unsupported Languages

Qwen-MT covers about 90 languages (check the vendor's current language table); a number of low-resource ones aren't covered and the UI auto-blocks them with a clear message (the in-app blocklist is authoritative): e.g. Kyrgyz (ky), Turkmen (tk), Tajik (tg), Mongolian (mn), Malayalam (ml), Uyghur (ug), Amharic (am), and dozens more.

## API relay & Built-in Proxy

Some providers' official endpoints block direct browser calls (CORS). The tool offers two proxy channels; text is never stored on our servers.

### API relay (user-controlled)


Every LLM provider except Gemini, Nvidia NIM, Azure OpenAI — 24 in total: DeepSeek, OpenAI, Claude, Qwen AI Platform, Kimi (Moonshot), Doubao (Volcengine), Xiaomi MiMo, Zhipu GLM, MiniMax, StepFun (阶跃星辰), Baidu ERNIE (Qianfan), Mistral, xAI (Grok), Cohere, YandexGPT (AI Studio), OpenRouter, Alibaba Bailian, TokenHub (Tencent), SiliconFlow, OpenCode Console, OpenCode Go, Groq, Cerebras, Custom (OpenAI-compatible) — offers an **API relay** toggle in settings. When enabled, requests are forwarded through the built-in Cloudflare worker (request body and auth headers only):

YandexGPT (AI Studio), TokenHub (Tencent), OpenCode Console, OpenCode Go **default to ON** because upstream sends no CORS headers or fails preflight. The rest start on direct and can be switched on when you hit a CORS wall.

- **The exceptions named above have no such switch**: Azure OpenAI points at your own resource root, so there is no fixed upstream for a relay to target; Nvidia NIM goes through the built-in proxy described in the next section; and Gemini puts the model name in the URL path, which a pass-through relay can't forward
- **Custom (OpenAI-compatible) has the switch, but does not relay arbitrary URLs**: the built-in public relay is not an open proxy — for `llm` it only forwards the two declared public quick-picks (**Together AI** and **Fireworks AI**). Custom third-party URLs you enter and local/private addresses (`127.0.0.1`, etc.) are never sent to the built-in relay and go direct instead
- **Self-hosted relay**: the relay switch is never grayed out — turning on **API relay** reveals the global **Relay address** field below it. Enter the origin of your own [`scripts/llm-proxy-worker.js`](https://github.com/rockbenben/web-tools-by-ai/blob/main/scripts/llm-proxy-worker.js) deployment to apply it across all relay-enabled services (to relay an unlisted third-party endpoint, add its chat-completions URL to `PROVIDER_URLS.llm` in your Worker). You can also point a provider's **API URL** directly at your own reverse proxy
- The relay passes through the server's `Retry-After` header, so rate-limit auto-slowdown is exactly as precise as direct calls

### Built-in Proxy (no switch)

DeepL and Nvidia NIM route through a built-in proxy by default, at `https://api-translate.aishort.top/api/deepl` and `https://api-translate.aishort.top/api/nvidia`. If you specify a custom API URL in settings, the proxy is bypassed and requests go directly to your URL.

## Custom Third-Party APIs

If a third-party model aggregator, API gateway, or self-hosted endpoint isn't in the built-in service list, configure it under **Custom (OpenAI-compatible)** — any endpoint that speaks `POST /v1/chat/completions` works here.

### Configuration example

Click **Translation service settings** in the API status block at the top of the page, then pick **Custom (OpenAI-compatible)** at the bottom of the **Aggregators & Self-hosted** group in the service list on the left, and fill in the four fields:

| Field         | How to fill it                                                                                                                                                                                             | Example                                                          |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| **Service**   | Pick `Custom (OpenAI-compatible)`                                                                                                                                                                          | `Custom (OpenAI-compatible)`                                     |
| **API URL**   | Paste the provider's Base URL (auto-completes to `/v1/chat/completions` when focus leaves the field); if the provider uses a non-standard path (e.g. `/inference/v1/chat/completions`), paste the full URL | `https://api.example.com/v1`                                     |
| **API Key**   | Key from the provider's dashboard (sent as `Authorization: Bearer <key>`; leave empty for unauthenticated local servers)                                                                                   | `sk-...`                                                         |
| **LLM Model** | Paste the exact **API model ID** from the provider's model catalog (not the UI display name). Multi-model aggregators usually require a vendor prefix                                                      | `vendor/model-name` or `meta-llama/Llama-3.3-70B-Instruct-Turbo` |

Click **Test API** to verify connectivity. If you switch between multiple custom endpoints, use **Save as new preset** at the top of the card to store each URL, key, and model set.

### CORS & timeout notes for third-party APIs

Web translation runs directly inside your browser. If an unlisted third-party API does not return browser CORS headers (`Access-Control-Allow-Origin` or fails `OPTIONS` preflight with 404/405), direct calls will fail with a network/CORS error — and turning on **API relay** with the **built-in public relay** will not help, because the built-in relay only forwards declared allowlisted endpoints and never relays arbitrary custom URLs.

Three ways to use such an API:

1. **Use the CLI (`yarn cli`, easiest)**: Node.js has no browser CORS restriction — pass `-m llm --url ... --api-key ... --model ...` directly (or export your web settings via **Back up with credentials** and load them with `-s`); see [Command-line translation](/en/guide/translation/cli.md)
2. **Deploy your own Cloudflare Worker relay**: host [`scripts/llm-proxy-worker.js`](https://github.com/rockbenben/web-tools-by-ai/blob/main/scripts/llm-proxy-worker.js), add the target's `/chat/completions` URL to `PROVIDER_URLS.llm`, then enable **API relay** and enter your Worker origin in **Relay address**
3. **Front it with a local CORS-enabled gateway**: route requests through LiteLLM / 9Router / OmniRoute or a local reverse proxy that adds CORS headers, then point Custom to `http://127.0.0.1:...`

:::tip Non-streaming requests & timeouts
**Custom (OpenAI-compatible)** sends `stream: false` and omits thinking parameters (following the server's own default). If a third-party gateway enforces a short timeout on non-streaming calls, prefer faster non-reasoning models or lower **Context lines** and **Concurrent lines**.
:::

### Self-hosted gateways and third-party inference platforms

Besides the local runtimes, **Custom (OpenAI-compatible)** offers five non-local / gateway quick-pick URLs — click to fill, no typing:

| Quick pick   | Default address                                          | Notes                                                                                                                                                     |
| ------------ | -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LiteLLM      | `http://127.0.0.1:4000/v1/chat/completions`              | Self-hosted proxy fronting 100+ upstream models behind one OpenAI-compatible API; allows browser cross-origin requests by default, so no extra CORS setup |
| 9Router      | `http://127.0.0.1:20127/v1/chat/completions`             | Self-hosted OpenAI-compatible gateway                                                                                                                     |
| OmniRoute    | `http://127.0.0.1:20128/v1/chat/completions`             | A TypeScript fork of 9Router — same idea, different default port                                                                                          |
| Together AI  | `https://api.together.ai/v1/chat/completions`            | Third-party inference platform hosting many open-weight models (also included in the built-in relay allowlist)                                            |
| Fireworks AI | `https://api.fireworks.ai/inference/v1/chat/completions` | Same idea                                                                                                                                                 |

LiteLLM used to be its own service entry; it has been folded into Custom, because like Together and Fireworks it is simply "an OpenAI-protocol address" and doesn't need a dedicated slot. Everything about using it still holds:

- **The URL is the credential**, and the **API key is optional** (skip it for a bare local proxy; fill it in if your proxy has a master / virtual key)
- **Model can stay empty**: when started with `litellm --model X` (the official quick-start) or with a `completion_model` server default, an empty model field follows the server's default; for multi-model config.yaml deployments, enter the model alias

## Local Model Setup

Want to run models locally for privacy? The tool works with any OpenAI-compatible local server. For decent translation quality with a generic LLM, use `qwen3-14b` or larger (32B-class works even better); on limited VRAM, switch to the translation-specialized [TranslateGemma](#translategemma) or [MiLMMT](#milmmt) — solid quality from 4B up (run those two on LM Studio / llama.cpp / koboldcpp, not Ollama — see below).

> In mainland China, download models from [ModelScope](https://www.modelscope.cn/models) — far faster than direct Hugging Face access or LM Studio's built-in downloader, and the official TranslateGemma repos are mirrored there.

:::warning Timing out a lot? Fix concurrency first, not the model
Local servers usually have **one parallel slot** (llama.cpp defaults to `--parallel 1`; LM Studio's Max Concurrent is single-digit), while this tool defaults to 10 concurrent lines. The surplus requests **queue on the server**, and each request's timeout clock starts the moment it is sent — on slow hardware the ones at the back of the queue expire before their turn ever comes.

Lower "Call Parameters → Concurrent lines" to **2-4** (or match your server's slot count) before raising "Advanced Settings → Timeout". Reducing concurrency rarely makes things slower: the server was computing them one at a time anyway.
:::

### Default Endpoints

| Tool      | Default endpoint                             |
| :-------- | :------------------------------------------- |
| LM Studio | `http://127.0.0.1:1234/v1/chat/completions`  |
| Ollama    | `http://127.0.0.1:11434/v1/chat/completions` |
| llama.cpp | `http://127.0.0.1:9931/v1/chat/completions`  |
| koboldcpp | `http://127.0.0.1:5001/v1/chat/completions`  |

These appear as quick-pick chips next to the URL field. Selecting one also surfaces that runtime's official docs link below the field — provider-level docs can't tell you how to get the server itself running.

:::danger Do not use Ollama for TranslateGemma / MiLMMT
These two pre-render their prompt and POST it to `/v1/completions`; the whole design rests on the server applying no template of its own. **Ollama still applies the Modelfile template on that endpoint**, so the carefully pre-rendered prompt gets wrapped a second time — in whatever template the imported GGUF happened to carry, which the client cannot control. Quality degrades for no visible reason and nothing errors. That is why Ollama is **absent** from these two services' chips; use LM Studio / llama.cpp / koboldcpp instead.

(Custom (OpenAI-compatible) uses `/v1/chat/completions`, where applying the template is exactly right — unaffected.)
:::

> **koboldcpp** is a single-file llama.cpp wrapper (no install, one .exe, built-in web UI). On its default port 5001 it serves both the KoboldAI API and an OpenAI-compatible one.

### TranslateGemma

Google's translation-specialized Gemma model, trained specifically for translation quality. Quick notes:

- **Pick "TranslateGemma" directly from the service list** — don't go through "Custom (OpenAI-compatible)" with `translategemma-4b-it` as the model name. The two take entirely different code paths: the dedicated TranslateGemma service makes line-by-line calls tailored to the Gemma translation model's I/O format, while Custom uses the generic LLM pipeline with batching and context markers — which causes dropped lines and slower runs on small (under 14B) models.
- The default URL points to LM Studio on port 1234; one click switches to llama.cpp / koboldcpp. **Do not use Ollama** — see the warning above
- **API key is optional**: leave it empty for a plain local server; if your deployment requires auth (LM Studio's "require API key", vLLM's `--api-key`, or a reverse proxy in front), fill it in and requests carry an `Authorization: Bearer` header
- Recommended models: **for an ordinary home PC, start with `translategemma-4b-it`** — compact, fast, and clean output. `translategemma-12b-it` / `27b-it` give higher quality but demand far more VRAM and compute
- **The model name can be left empty**: an empty field sends no model, so the server uses whatever it currently has loaded. Model ids are decided by the runtime (LM Studio, Ollama and llama.cpp each report their own, quantization suffixes included) — on a 404 "model not found", clearing the field is usually faster than guessing the name
- **12B's "multiple options" noise**: this is the model's own behavior, not an integration issue. In testing, 12B often returns several candidate translations for the same sentence with no fixed format — the tool can't filter them out, so the output is full of noise. On home hardware, stick with 4B; if you want to use 12B, verify the output is clean on a short sample before running a full batch
- **Prompt settings don't apply**: like Qwen-MT, it's a machine-translation service — the prompt is built into the call format; system/user prompts only affect LLM providers
- **Source language must be explicit** — auto-detect isn't supported
- **Limited language coverage**: 53 mainstream languages are selectable in the tool (Google's WMT24++ benchmark scope). Most others — including Cantonese (yue), Bhojpuri (bho), Wolof (wo), Aragonese (an), Guarani (gn), Kurdish (ckb/kmr) — are blocked by the UI. Use DeepL / Google / Azure / Qwen-MT for broader coverage

### MiLMMT

Xiaomi's open-source translation model [MiLMMT-46](https://huggingface.co/xiaomi-research/MiLMMT-46-12B-v1.0) (also Gemma3-derived; 1B / 4B / 12B, with community GGUF quants). Usage mirrors TranslateGemma, with one trap that's specific to it:

- **Pick "MiLMMT" directly from the service list** — this matters even more here than for TranslateGemma. Xiaomi state on the model's discussion page that post-training **largely stripped away its instruction-following**: tags and instructions are treated as noise, not commands. Going through "Custom (OpenAI-compatible)" splices your system prompt straight into the model's input and wrecks the output. The dedicated MiLMMT service calls it line by line in the exact format from the official model card, with no prompt mixed in
- The default URL points to LM Studio on port 1234; one click switches to llama.cpp / koboldcpp. **Do not use Ollama** — see the warning above
- **API key is optional**: leave it empty for a plain local server; fill it in if your deployment requires auth
- Recommended models: the default `MiLMMT-46-4B-v1.0` suits a consumer GPU; 1B runs on CPU alone, 12B gives higher quality
- **The model name must match what your runtime has loaded — when in doubt, leave it empty**: an empty field sends no model, so the server uses whatever is currently loaded. Faster than guessing the name after a 404
- **Prompt settings, glossary and context translation all have no effect** — same reason as above: the model can't take instructions. Use an LLM provider or Qwen-MT when you need terminology control
- **Source language must be explicit** — the prompt hard-codes the source language name; the model has no auto-detect mode
- **47 languages selectable** (Xiaomi brand it as 46 language families): **Cantonese (yue) is supported** (TranslateGemma is not), along with Kazakh / Uzbek / Azerbaijani / Lao / Burmese / Khmer / Malay; but **Ukrainian (uk), Serbian (sr) and the Baltic three are not**, and Indic coverage stops at Bengali / Hindi / Tamil / Urdu. Unsupported languages are blocked by the UI. 39 languages are shared with TranslateGemma

> Xiaomi say instruction-following and glossary support are planned for a future release. Until then, treat it as a pure MT engine.

### Solving CORS Issues

If a local model can't be reached, the two usual culprits:

**Step 1: Disable ad/privacy extensions**, then refresh and retry.

**Step 2: Enable CORS on the local server.**

#### Ollama

Run this once in PowerShell (Win + X to open Terminal) to enable it permanently:

```powershell
[System.Environment]::SetEnvironmentVariable('OLLAMA_ORIGINS', '*', 'User')
```

> `*` allows all origins. For tighter security, use a specific domain like `http://192.168.2.20:3000`.

Restart the Ollama service for the change to take effect. To enable temporarily, set the variable when starting:

```bash
OLLAMA_ORIGINS="*" ollama serve
```

#### LM Studio

1. Open the "Developer" icon in the left menu
2. Go to the local server settings page, click "Settings" at the top
3. Check the "Enable CORS" box

![LM Studio CORS settings screenshot](https://img.newzone.top/2025-06-18-09-36-55.png?imageMogr2/format/webp)

That's it — local models should work now. If you're still stuck, check for port conflicts and look at the browser console for the actual error. (Special thanks to _mrfragger_ for the configuration tips.)

## Language code reference

The tool translates between 130+ languages, grouped by region. When configuring multiple languages at once, use the codes below (e.g. `en, zh, ja, ko`):


### undefined

| Code      | Native             | English               | 中文       |
| --------- | ------------------ | --------------------- | -------- |
| `en`      | English            | English               | 英语       |
| `zh`      | 简体                 | Chinese (Simplified)  | 中文       |
| `zh-hant` | 繁體                 | Chinese (Traditional) | 繁体中文     |
| `es`      | Español            | Spanish               | 西班牙语     |
| `fr`      | Français           | French                | 法语       |
| `de`      | Deutsch            | German                | 德语       |
| `ja`      | 日本語                | Japanese              | 日语       |
| `ko`      | 한국어                | Korean                | 韩语       |
| `hi`      | हिन्दी             | Hindi                 | 印地语      |
| `ar`      | العربية            | Arabic                | 阿拉伯语     |
| `ru`      | Русский            | Russian               | 俄语       |
| `pt-br`   | Português (Brasil) | Portuguese (Brazil)   | 葡萄牙语（巴西） |
| `id`      | Bahasa Indonesia   | Indonesian            | 印尼语      |
| `vi`      | Tiếng Việt         | Vietnamese            | 越南语      |
| `it`      | Italiano           | Italian               | 意大利语     |
| `yue`     | 粵語                 | Cantonese             | 粤语       |

### undefined

| Code    | Native               | English               | 中文        |
| ------- | -------------------- | --------------------- | --------- |
| `pl`    | Polski               | Polish                | 波兰语       |
| `uk`    | Українська           | Ukrainian             | 乌克兰语      |
| `nl`    | Nederlands           | Dutch                 | 荷兰语       |
| `ro`    | Română               | Romanian              | 罗马尼亚语     |
| `el`    | Ελληνικά             | Greek                 | 希腊语       |
| `hu`    | Magyar               | Hungarian             | 匈牙利语      |
| `sv`    | Svenska              | Swedish               | 瑞典语       |
| `cs`    | Čeština              | Czech                 | 捷克语       |
| `pt-pt` | Português (Portugal) | Portuguese (Portugal) | 葡萄牙语（葡萄牙） |
| `ca`    | Català               | Catalan               | 加泰罗尼亚语    |
| `sr`    | Српски               | Serbian               | 塞尔维亚语     |
| `bg`    | Български            | Bulgarian             | 保加利亚语     |
| `hy`    | Հայերեն              | Armenian              | 亚美尼亚语     |
| `da`    | Dansk                | Danish                | 丹麦语       |
| `sq`    | Shqip                | Albanian              | 阿尔巴尼亚语    |
| `fi`    | Suomi                | Finnish               | 芬兰语       |
| `nb`    | Norsk bokmål         | Norwegian             | 挪威语       |
| `sk`    | Slovenčina           | Slovak                | 斯洛伐克语     |
| `hr`    | Hrvatski             | Croatian              | 克罗地亚语     |
| `be`    | Беларуская           | Belarusian            | 白俄罗斯语     |
| `scn`   | Sicilianu            | Sicilian              | 西西里语      |
| `ka`    | ქართული              | Georgian              | 格鲁吉亚语     |
| `lmo`   | Lombard              | Lombard               | 伦巴第语      |
| `lt`    | Lietuvių             | Lithuanian            | 立陶宛语      |
| `gl`    | Galego               | Galician              | 加利西亚语     |
| `bs`    | Bosanski             | Bosnian               | 波斯尼亚语     |
| `sl`    | Slovenščina          | Slovenian             | 斯洛文尼亚语    |
| `mk`    | Македонски           | Macedonian            | 马其顿语      |
| `lv`    | Latviešu             | Latvian               | 拉脱维亚语     |
| `et`    | Eesti                | Estonian              | 爱沙尼亚语     |
| `is`    | Íslenska             | Icelandic             | 冰岛语       |
| `mt`    | Malti                | Maltese               | 马耳他语      |
| `cy`    | Cymraeg              | Welsh                 | 威尔士语      |
| `ga`    | Gaeilge              | Irish                 | 爱尔兰语      |
| `br`    | Brezhoneg            | Breton                | 布列塔尼语     |
| `eu`    | Euskara              | Basque                | 巴斯克语      |
| `yi`    | ייִדיש               | Yiddish               | 意第绪语      |
| `lb`    | Lëtzebuergesch       | Luxembourgish         | 卢森堡语      |
| `oc`    | Occitan              | Occitan               | 奥克语       |
| `an`    | Aragonés             | Aragonese             | 阿拉贡语      |
| `la`    | Latina               | Latin                 | 拉丁语       |
| `eo`    | Esperanto            | Esperanto             | 世界语       |

### undefined

| Code  | Native | English            | 中文    |
| ----- | ------ | ------------------ | ----- |
| `tr`  | Türkçe | Turkish            | 土耳其语  |
| `he`  | עברית  | Hebrew             | 希伯来语  |
| `fa`  | فارسی  | Persian            | 波斯语   |
| `ur`  | اردو   | Urdu               | 乌尔都语  |
| `ps`  | پښتو   | Pashto             | 普什图语  |
| `prs` | دری    | Dari               | 达里语   |
| `ckb` | کوردی  | Kurdish (Sorani)   | 中库尔德语 |
| `kmr` | Kurdî  | Kurdish (Kurmanji) | 北库尔德语 |

### undefined

| Code | Native     | English     | 中文    |
| ---- | ---------- | ----------- | ----- |
| `uz` | Oʻzbekcha  | Uzbek       | 乌兹别克语 |
| `kk` | Қазақ тілі | Kazakh      | 哈萨克语  |
| `ky` | Кыргызча   | Kyrgyz      | 吉尔吉斯语 |
| `tk` | Türkmençe  | Turkmen     | 土库曼语  |
| `az` | Azərbaycan | Azerbaijani | 阿塞拜疆语 |
| `tg` | Тоҷикӣ     | Tajik       | 塔吉克语  |
| `mn` | Монгол     | Mongolian   | 蒙古语   |
| `ba` | Башҡортса  | Bashkir     | 巴什基尔语 |
| `tt` | Татар теле | Tatar       | 鞑靼语   |
| `ug` | ئۇيغۇرچە   | Uyghur      | 维吾尔语  |

### undefined

| Code  | Native    | English      | 中文     |
| ----- | --------- | ------------ | ------ |
| `bn`  | বাংলা     | Bengali      | 孟加拉语   |
| `mr`  | मराठी     | Marathi      | 马拉地语   |
| `te`  | తెలుగు    | Telugu       | 泰卢固语   |
| `ta`  | தமிழ்     | Tamil        | 泰米尔语   |
| `gu`  | ગુજરાતી   | Gujarati     | 古吉拉特语  |
| `kn`  | ಕನ್ನಡ     | Kannada      | 卡纳达语   |
| `pa`  | ਪੰਜਾਬੀ    | Punjabi      | 旁遮普语   |
| `ml`  | മലയാളം    | Malayalam    | 马拉雅拉姆语 |
| `bho` | भोजपुरी   | Bhojpuri     | 博杰普尔语  |
| `mai` | मैथिली    | Maithili     | 迈蒂利语   |
| `ne`  | नेपाली    | Nepali       | 尼泊尔语   |
| `si`  | සිංහල     | Sinhala      | 僧伽罗语   |
| `as`  | অসমীয়া   | Assamese     | 阿萨姆语   |
| `gom` | कोंकणी    | Konkani      | 孔卡尼语   |
| `sa`  | संस्कृतम् | Sanskrit     | 梵语     |
| `dv`  | ދިވެހި    | Dhivehi      | 迪维希语   |
| `or`  | ଓଡ଼ିଆ     | Odia (Oriya) | 奥里亚语   |

### undefined

| Code  | Native             | English            | 中文         |
| ----- | ------------------ | ------------------ | ---------- |
| `th`  | ไทย                | Thai               | 泰语         |
| `lo`  | ລາວ                | Lao                | 老挝语        |
| `my`  | မြန်မာ             | Burmese            | 缅甸语        |
| `km`  | ខ្មែរ              | Khmer              | 高棉语        |
| `ms`  | Bahasa Melayu      | Malay              | 马来语        |
| `fil` | Tagalog            | Filipino (Tagalog) | 菲律宾语（塔加拉语） |
| `jv`  | Basa Jawa          | Javanese           | 爪哇语        |
| `su`  | Basa Sunda         | Sundanese          | 巽他语        |
| `ace` | Acèh               | Acehnese           | 亚齐语        |
| `pag` | Salitan Pangasinan | Pangasinan         | 邦阿西楠语      |
| `pam` | Kapampangan        | Kapampangan        | 邦板牙语       |
| `ceb` | Cebuano            | Cebuano            | 宿务语        |

### undefined

| Code | Native            | English         | 中文    |
| ---- | ----------------- | --------------- | ----- |
| `sw` | Kiswahili         | Swahili         | 斯瓦希里语 |
| `ha` | هَرْشٜىٰن هَوْسَا | Hausa           | 豪萨语   |
| `am` | አማርኛ              | Amharic         | 阿姆哈拉语 |
| `ig` | Igbo              | Igbo            | 伊博语   |
| `wo` | Wolof             | Wolof           | 沃洛夫语  |
| `xh` | isiXhosa          | Xhosa           | 科萨语   |
| `zu` | isiZulu           | Zulu            | 祖鲁语   |
| `af` | Afrikaans         | Afrikaans       | 南非荷兰语 |
| `om` | Afaan Oromoo      | Oromo           | 奥罗莫语  |
| `st` | Sesotho           | Southern Sotho  | 南索托语  |
| `tn` | Setswana          | Tswana          | 茨瓦纳语  |
| `ts` | Xitsonga          | Tsonga          | 聪加语   |
| `mg` | Malagasy          | Malagasy        | 马拉加西语 |
| `ln` | Lingála           | Lingala         | 林加拉语  |
| `aa` | Qafar af          | Afar            | 阿法尔语  |
| `ff` | Fulfulde          | Fulani          | 富拉语   |
| `rw` | Ikinyarwanda      | Kinyarwanda     | 卢旺达语  |
| `lg` | Oluganda          | Luganda         | 卢干达语  |
| `rn` | Ikirundi          | Rundi (Kirundi) | 隆迪语   |
| `sn` | ChiShona          | Shona           | 绍纳语   |
| `so` | Soomaali          | Somali          | 索马里语  |
| `tw` | Twi               | Twi             | 契维语   |
| `yo` | Yorùbá            | Yoruba          | 约鲁巴语  |

### undefined

| Code | Native         | English        | 中文      |
| ---- | -------------- | -------------- | ------- |
| `ht` | Kreyòl ayisyen | Haitian Creole | 海地克里奥尔语 |
| `qu` | Runa Simi      | Quechua        | 克丘亚语    |
| `ay` | Aymar aru      | Aymara         | 艾马拉语    |
| `gn` | Avañe'ẽ        | Guarani        | 瓜拉尼语    |
| `mi` | Māori          | Maori          | 毛利语     |
