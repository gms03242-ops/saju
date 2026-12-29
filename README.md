# Eight Letters · Korean Saju Studio (MVP prototype)

A single-folder, zero-dependency static site for validating global demand for a
Korean Saju (사주) reading service. **Trilingual: English / 한국어 / 日本語** (switcher in the
header; defaults to EN, saved in `localStorage` under `el.lang.v1`).

- **Deliverable:** `index.html` (one self-contained file — no CDN fonts, images or scripts)
- **Preview name:** Eight Letters · Korean Saju Studio
- **Prototype stage:** demand validation only — **no payments, no card fields, no uploads**
- **Chatbot:** an in-page, **local / data-aware** Saju Guide (no external LLM calls — see below)

## What works

1. **Birth input** — name (optional), date, time (optional with “I don't know my
   birth time” → 3-pillar mode), birth time-zone offset, gender (optional, used only
   for the traditional luck-cycle direction note). Three one-tap demo charts.
2. **Real Four Pillars engine** (no hardcoded results):
   - Year pillar from Lichun (solar longitude 315°) found by bisection on an
     astronomical solar-longitude formula (Meeus, ~0.01° ≈ a few minutes).
   - Month pillar from the 30° solar-term month (12 절) at the birth moment.
   - Day pillar from the continuous 60-day cycle: `(JDN + 49) mod 60` (甲子 = 0).
   - Hour pillar from twelve 2-hour branches + the five-rats rule (五鼠遁).
     Time zone offset shifts the moment used for solar terms; the day pillar uses
     the local birthday with the 23:00 zi-hour boundary (자시설).
3. **Day Master (일간) archetypes** — all ten stems (甲乙丙丁戊己庚辛壬癸) with
   vivid, warm English: epithet, one-line essence, personality, strengths, shadows,
   recharge, work rhythm, love rhythm, and a seasonal note built from the month branch.
4. **Five Elements balance (오행)** — counts the 6 or 8 visible letters, animated bar
   chart, dominant/missing callouts, and practical balancing tips (colour, place,
   practice, rhythm) for the two weakest elements.
5. **2027 Fire Goat (丁未) preview** — the year's stem/branch mapped to the Day Master's
   element into five plain-English themes (Express & Create / Peer & Momentum /
   Support & Study / Pressure & Growth / Wealth & Focus), with the actual ten-god
   names (십성, e.g. 정재 · Direct Wealth) shown in the technical footnote.
6. **Saju Guide chatbot (local, chart-aware, zero network)** — chapter 05 of the result:
   - 6 one-tap starter chips per language (personality, 2027 outlook, career & strengths,
     love & relationships, element balance, 4 pillars) plus free-text input.
   - Keyword/intent matching in EN / KO / JA covering greeting, help, about-saju,
     personality, strengths, weaknesses, career, money, love & compatibility, health/energy,
     2027, element balance, pillars, day master, season, thanks/farewell, with a graceful
     fallback. Answers are composed from the **currently calculated chart** (Day Master,
     pillars, element counts, strongest/weakest/missing element, 2027 theme & ten gods).
   - Typing indicator, message bubbles, chat history in `localStorage` (`el.chat.v1`, keyed by
     chart fingerprint + language), auto-clear with a notice when the chart changes, and a
     “Clear chat” button. Health/money answers carry non-medical / non-financial notes.
   - **This is NOT a live LLM.** It is a deterministic local guide that reads your own chart;
     it makes no claim of calling a paid AI API. See “Connect a real LLM later” for how to put
     a serverless LLM behind it when deploying outside Pickle.
7. **Trilingual UI (English / 한국어 / 日本語)** — segmented `EN | KO | JA` switcher in the
   header. Every label, form field, pillar label, all 10 Day Master archetypes,
   five-element descriptions/tips, 2027 themes, snapshot card & PNG text, waitlist/modal/footer
   copy, validation/toast messages and chatbot replies are translated. The Manseryeok
   calculation engine is unchanged.
8. **Shareable snapshot** — an in-page card, “Copy text” (clipboard + a plain selectable
text box for phones where clipboard is blocked — press & hold to copy), and
   “Save image (PNG)” drawn on a 1080×1350 canvas (also shown inline for long-press saving).
9. **Concept offer / waitlist / feedback** — Full Reading ($24 concept, 25 pages) and
   Compatibility Check ($9 concept) cards, a clearly labelled preview modal, email
   waitlist and a “Would you pay $24?” vote. Everything is stored in `localStorage`
   on the device only (`el.waitlist.*`, `el.feedback.pay.v1`, `el.chart.v1`, `el.lang.v1`, `el.chat.v1`).
10. **Look & feel** — hanji-ivory editorial almanac sheet, vermilion seal, ink
    typography (Bodoni Moda / Hahmlet / Pretendard in Pickle; system serif fallbacks
    elsewhere), five-element palette, light + night mode, phone-first responsive with
    wide desktop layout (`<html data-wide>`).

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site / Pickle mini-app (built — open directly or deploy) |
| `tools/build.py` | Concatenates `tools/src/*` into the single-file `index.html` |
| `tools/src/style.css`, `extra.css` | Base almanac look + language switcher & chatbot styles |
| `tools/src/body.html` | Markup (static text uses `data-i18n` keys) |
| `tools/src/core.js`, `math.js` | Shared constants, helpers, and the unchanged Four Pillars engine |
| `tools/src/lang_en.js`, `lang_ko.js`, `lang_ja.js` | Full language packs (UI + content + chatbot) |
| `tools/src/app.js` | Rendering, form, snapshot canvas, chat, language switching, events |
| `tools/verify.py` | Python reference mirror + 14 test cases + solar-term checks |
| `tools/test_js.py` | Runs the **actual page JavaScript** in QuickJS (math, DOM flow, 3 languages, chatbot, pack parity, no-external-URL check) |
| `tools/qa_i18n.py` | Headless-Chrome QA: switches EN/KO/JA, drives the chatbot, checks overflow/requests, saves preview shots |
| `tools/sample-snapshot.png` | Sample 1080×1350 snapshot generated from the page |
| `preview/*.png` | Headless-Chrome screenshots (v0.1 shots + `03-mobile-chatbot-ko.png`, `04-mobile-ja.png` for v0.2) |

## Build (after editing `tools/src/*`)

```bash
python3 tools/build.py      # rewrites index.html from tools/src/*
python3 tools/verify.py
python3 tools/test_js.py    # QuickJS: math + flow + i18n + chatbot
python3 tools/qa_i18n.py    # Playwright + headless Chrome (optional; set CHROME_BIN if needed)
```

## Run locally

```bash
# simply open the file
open index.html            # or double-click it

# or serve it
python3 -m http.server 8000
# → http://localhost:8000/index.html
```

## Verify the math

```bash
python3 tools/verify.py          # reference mirror (stdlib only)
pip install quickjs              # only needed for the JS test
python3 tools/test_js.py         # executes the page's own JS; prints PASS/FAIL
```

Key verified references (all PASS):

| Case | Expected pillars (연 월 일 시) | Source of truth |
| --- | --- | --- |
| 2000-01-01 12:00 KST | 己卯 丙子 戊午 戊午 | 일주 戊午 reference |
| 1996-12-21 10:00 KST | 丙子 庚子 壬辰 乙巳 | 만세력 page (壬辰 日, 丙子年 庚子月) |
| 2026-12-29 10:45 KST | 丙午 庚子 丁丑 乙巳 | 오늘의 일진 pages (丁丑日, 丙午年 庚子月) |
| 2024-02-04 10:00 KST (before 입춘 17:27) | 癸卯 乙丑 戊戌 丁巳 | 입춘 17:27:08 boundary |
| 2024-02-04 18:00 KST (after 입춘) | 甲辰 丙寅 戊戌 辛酉 | same boundary, other side |
| 1985-03-21 08:00 UTC-5 | 乙丑 己卯 己未 戊辰 | 만세력 page (乙丑年 己卯月 己未日) |
| 2000-01-01 23:30 KST | 己卯 丙子 己未 甲子 | zi-hour shifts the day pillar |
| 1996-12-21 (no time) | 丙子 庚子 壬辰 — | 3-pillar mode |

Solar-term times vs published KASI-style values: 2027 소한 23:06 (pub. 23:09),
1996 대설 05:09 (pub. 05:14), 1996 동지 23:06 (pub. 23:06), 2024 입춘 17:21 (pub. 17:27).

Limits to know: range 1900–2050, standard clock time (no true-solar-time longitude
correction), day turns at 23:00. Born within a few minutes of a solar-term boundary →
the page shows a note when the time is unknown (month pillar assumed from midday).

## Connect a real LLM later (serverless, outside Pickle)

Inside Pickle a mini-app runs shut off from the network, so the chatbot in `index.html` is a
**local, data-aware guide** — it never calls an external API. If you deploy the same page to
Vercel / Cloudflare Pages as a normal website and want a real generative AI behind it, add a
thin serverless function and call **only that function** from the page. Never put an API key
in `index.html`.

**1) Serverless endpoint (same origin — no key exposure, no CORS)**
- **Vercel:** `api/chat.js` (Node or Edge function) — export a default `handler(req, res)`.
- **Cloudflare Workers / Pages Functions:** `functions/api/chat.js` with
  `export async function onRequestPost(context) { … }`; keep the key in Worker secrets
  (`env.OPENAI_API_KEY` / `env.GEMINI_API_KEY` / `env.ANTHROPIC_API_KEY`).
- Only one place in the page needs to change: `sendChat()` in `tools/src/app.js`. Try
  `await fetch('api/chat', { method:'POST', headers:{'content-type':'application/json'}, body: JSON.stringify(payload) })`,
  and fall back to the local `chatReply(text)` if the request fails, is rate-limited, or the
  user is offline.

**2) Payload — send chart context, not free-form history only**

```json
{
  "lang": "ko",
  "question": "내 장점이 뭐야?",
  "chart": {
    "dayMaster": { "stem": "壬", "element": "Water", "yinYang": "yang" },
    "pillars": ["壬申", "丁未", "壬辰", "丁未"],
    "counts": { "Wood": 0, "Fire": 2, "Earth": 3, "Metal": 1, "Water": 2 },
    "strongest": "Earth", "weakest": "Wood", "missing": ["Wood"],
    "year2027": { "stem": "丁", "branch": "未", "theme": "Wealth & Focus",
                  "tenGods": ["Direct Wealth", "Direct Officer"] },
    "threePillarMode": false
  },
  "history": [ { "role": "user", "content": "…" }, { "role": "assistant", "content": "…" } ]
}
```

`chatCtx()` / `chatReply()` in `tools/src/app.js` already have every value above. Do **not**
send the user's name, email or exact birth date/time — the derived chart facts are enough.

**3) System prompt (short and safe)**
- “You are a warm, concise Korean Saju (사주) guide. Answer only from the supplied chart JSON
  and the traditional meanings given. Reply in the requested language (en / ko / ja).”
- Tone: reflective, practical, never fatalistic. Max ~180 words, short paragraphs + bullets.
- Hard rules: no medical, legal, financial or psychological advice or predictions about death,
  illness, pregnancy, lawsuits or guaranteed wealth; no deterministic claims; suggest a
  professional for real health/money/legal matters; note it is for reflection and fun.
- Grounding: if the question is outside the chart or not covered by the JSON, say so and offer
  a chart-related topic instead of inventing facts.

**4) Provider call (pick one, server-side)**
- **OpenAI:** `POST https://api.openai.com/v1/chat/completions` — `model: 'gpt-4o-mini'` (or newer),
  `messages: [system, …history, user]`, `max_tokens: 500`, `temperature: 0.7`.
- **Google Gemini:** `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=…`
  — `systemInstruction` + `contents`; keep the key in the serverless env.
- **Anthropic Claude:** `POST https://api.anthropic.com/v1/messages` — `model: 'claude-haiku-4-5'`
  (or newer), `system: '…'`, `max_tokens: 500`, header `anthropic-version: 2023-06-01`.

**5) Rate limits, cost and abuse (essential before going public)**
- Rate limit per IP inside the function (Upstash Redis `@upstash/ratelimit`, Cloudflare KV or
  Durable Objects): e.g. 10–20 requests/minute and 100–300/day per IP.
- Cap input size (`question ≤ 300 chars`), trim history to the last ~8 turns, `max_tokens ≤ 500`,
  and reject requests without a valid `chart` object.
- Add a global daily budget counter and an `Origin` check (must match your site) so strangers
  cannot script the endpoint.
- Optionally cache identical (lang + chart-hash + question) answers in KV for a few hours.
- Keep the local `chatReply()` fallback so the page still works when the API is down or the
  limit is hit — and label answers as AI-generated when server mode is on.
- If chart data starts going to a third party, update the footer/privacy wording (what is sent,
  why, how to delete), and re-check the Korean 공무원 겸직 rule before any monetisation.

## Deploy free (when ready to share the link)

The site is one file with no build step — any static host works.

- **GitHub Pages:** create a repo → upload `index.html` → Settings → Pages → Deploy from branch `main` / root → live at `https://<user>.github.io/<repo>/`
- **Vercel:** `npm i -g vercel` (or the web dashboard) → run `vercel` in this folder → accept defaults → live at `https://<project>.vercel.app`
- **Netlify:** drag-and-drop this folder onto https://app.netlify.com/drop → live instantly (or connect a repo)
- **Cloudflare Pages:** connect repo or “Direct Upload” the folder

## Before turning on anything real (important)

- **겸직 규정 먼저 확인:** 문석주 님은 국가공무원입니다. 유료 판매·광고수익 등 영리업무는
  국가공무원법상 겸직 제한(영리업무 금지, 겸직허가)에 걸릴 수 있으니, 결제·수익화를 켜기 전에
  소속 기관(방송미디어통신위원회) 인사·복무 담당에 겸직 가능 여부를 반드시 확인하세요.
  이 프로토타입은 결제·카드정보 수집·계정 생성·외부 전송이 전혀 없습니다.
- **Waitlist is localStorage only.** To actually collect emails, connect a form service
  (e.g. Buttondown, Formspree, MailerLite) or a small backend — and add a short privacy
  notice (what you collect, why, how to delete).
- **No analytics/tracking is included.** Add one only after deciding what you need (and
  disclose it). The page makes zero network requests today.
- **Copy review:** the readings are written for reflection and entertainment; the footer
  already says it is not medical, legal, financial or psychological advice. Keep that line
  on any public deployment.
- Demo personas (Mira, Noah, June) are fictional. No personal data of the site owner is
  stored anywhere in this prototype.
- **Working name only:** “Eight Letters · Korean Saju Studio” is a placeholder brand for the
  prototype; no domain is referenced anywhere in the page (the old mock footer domain was
  removed after finding it belongs to someone else). Pick and check a real domain before launch.
