> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Crypto Telegram Bot — Telegram Crypto Analysis Bot

# ⚠️ ɴᴏᴛ ɪɴᴠᴇsᴛᴍᴇɴᴛ ᴀᴅᴠɪᴄᴇ ⚠️

Send a coin; it pulls **real OHLCV data** from the exchange, calculates technical indicators in pure Python, and produces a probabilistic technical scenario using an **OpenAI-compatible LLM** (vision-capable). If you want, also send a **chart image** — the model then interprets both the image and the real data together.

> ⚠️ **This bot does not give investment advice.** The output is a probabilistic technical scenario based on historical price data; it makes no claim to certainty. Do your own research.

---

## What does it do?

- **Chat mode** — talk to the bot _as if in conversation_: type **"look at BTC's 3-month data and make a prediction"** and it parses your request (symbol + timeframe + duration + what you want) with the LLM, pulls the right data, and does **exactly what you asked for**.
- **Real data** — fetches OHLCV from the exchange across multiple timeframes via `ccxt`, never fabricates anything.
- **Pure Python indicators** — `RSI`, `MACD`, `EMA`, `Bollinger`, `ATR`, `ADX`, `Stochastic`, plus automatic **support/resistance** levels. `pandas`/`ta` are **not used**.
- **AI interpretation** — feeds the indicator summary (and the chart image, if any) to an OpenAI-compatible LLM API; receives direction, confidence score, entry zone, stop-loss, targets, and invalidation condition as **JSON**.
- **Image + data together** — if you send a candlestick chart photo, the `vision`-capable model also interprets patterns and trendlines.
- **Customizable** — set the bot's name and response tone with `BOT_NAME` / `persona.txt`; ready-made personalities live in the `persona/` folder.
- **News reading** — pulls current headlines about the symbol from Google News and adds them to the AI's analysis as extra context (if they conflict with the technical data, technical data takes priority). Toggle with `/haber ac` / `/haber kapat`.
- **Access control** — if you set `ALLOWED_USER_IDS`, **only you** (or the people you allow) can use the bot; perfect for running it privately in your own Telegram.
- **Accuracy test** — the `/dogruluk` command runs the AI's predictions on historical points and measures the hit rate.
- **Rate-limit** — per-user per-minute request limit (default `5`).

---

## Installation

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

Dependencies: `python-telegram-bot`, `ccxt`, `requests`, `python-dotenv`.

> **Note:** The indicators are intentionally written in **pure Python**. Because the WDAC security policy on the development machine blocked unsigned local DLLs (`numpy.random`, `pandas`, `Pillow`), `pandas`/`ta` are not used — this makes the bot runnable in any environment without extra compilation.

---

## Configuration (`.env`)

Copy `.env.example` to `.env` and fill it in:

```powershell
copy .env.example .env
```

```env
TELEGRAM_BOT_TOKEN=buraya_telegram_token   # obtained from BotFather
LLM_API_KEY=sk-...                          # OpenAI-compatible API key
LLM_BASE_URL=https://api.openai.com/v1      # OpenAI-compatible API endpoint
LLM_MODEL=gpt-4o-mini                       # model to use (vision-capable)
LLM_FALLBACK_MODELS=                        # fallbacks to try if the main model fails (comma-separated)
BOT_NAME=Kripto Analiz Botu                 # bot name
BOT_PERSONA=                                # response tone/personality (optional)
ALLOWED_USER_IDS=                           # empty=open to everyone; if set, only these ids
EXCHANGE_ID=binance                         # ccxt exchange id: bybit, okx, kucoin...
```
TIMEFRAMES=1h,4h,1d                         # analiz edilecek zaman aralıkları
CANDLE_LIMIT=200                            # her aralık için çekilecek mum sayısı
RATE_LIMIT_PER_MIN=5                        # kullanıcı başına dakikalık istek limiti
NEWS_ENABLED=true                           # haber okuma başlangıçta açık mı (/haber ile değişir)
NEWS_MAX_ITEMS=5                            # analize dahil edilecek en fazla haber başlığı
```

| Değişken | Varsayılan | Açıklama |
|----------|-----------|----------|
| `TELEGRAM_BOT_TOKEN` | — | [@BotFather](https://t.me/BotFather)'a `/newbot` yazıp alınan token (**zorunlu**) |
| `LLM_API_KEY` | — | OpenAI uyumlu API anahtarı, `sk-` ile başlar (**zorunlu**) |
| `LLM_BASE_URL` | `https://api.openai.com/v1` | OpenAI uyumlu API adresi (istediğin sağlayıcı) |
| `LLM_MODEL` | `gpt-4o-mini` | Ana model (vision destekli olmalı) |
| `LLM_FALLBACK_MODELS` | — | Ana model başarısız olursa denenecek yedek modeller (virgülle) |
| `BOT_NAME` | `Kripto Analiz Botu` | Botun adı (kişiliğe eklenir) |
| `BOT_PERSONA` | — | Botun cevap tonu/kişiliği (serbest metin, opsiyonel). `persona.txt` doluysa onu ezer — bkz. [Kişilik (persona)](#-kişilik-persona) |
| `ALLOWED_USER_IDS` | — | **Boşsa herkese açık.** Doluysa yalnızca bu Telegram id'leri kullanabilir (virgülle). Kendi id'ni [@userinfobot](https://t.me/userinfobot)'tan öğren |
| `EXCHANGE_ID` | `binance` | ccxt borsa id |
| `TIMEFRAMES` | `1h,4h,1d` | Analiz zaman aralıkları (virgülle) |
| `CANDLE_LIMIT` | `200` | Aralık başına mum sayısı |
| `RATE_LIMIT_PER_MIN` | `5` | Kullanıcı başına dakikalık limit |
| `NEWS_ENABLED` | `true` | Bot açılışta haber okuma açık mı (çalışırken `/haber ac`\|`kapat` ile değişir, kalıcı değildir) |
| `NEWS_MAX_ITEMS` | `5` | Analize dahil edilecek en fazla haber başlığı |

Model başlangıçta `config.validate()` ile doğrulanır; token veya API anahtarı eksikse bot açılmaz.

### 🎭 Kişilik (persona)

Botun cevap tonu, kök dizindeki **`persona.txt`** dosyasından okunur (doluysa `.env`'deki `BOT_PERSONA`'yı ezer). `persona/` klasöründe hazır kişilikler bulunur:

| Dosya | Ton |
|-------|-----|
| `persona/kisa-net.txt` | Kısa, net, sadece bilgi + tek cümlelik kısa sebep (varsayılan) |
| `persona/samimi-arkadas.txt` | Sıcak, sohbet eder gibi, terimleri açıklar |
| `persona/profesyonel-analist.txt` | Kurumsal, resmi rapor tonu |
| `persona/agresif-trader.txt` | Kendinden emin, trader jargonlu |
| `persona/temkinli-mentor.txt` | Öğretici, riski sık vurgulayan |
| `persona/esprili-rahat.txt` | Rahat, esprili ama doğruluktan ödün vermeyen |
| `persona/veri-bilimci.txt` | Sayı/olasılık odaklı, ölçülebilir gerekçeler |

Kişilik değiştirmek için istediğin dosyanın içeriğini `persona.txt`'ye kopyala:

```powershell
copy persona\samimi-arkadas.txt persona.txt
```

Kendi kişiliğini de yazabilirsin — `persona.txt`'yi doğrudan düzenlemen yeterli. Bot yeniden başlatıldığında yeni kişilik devreye girer.

### 📰 Haber okuma

Bot, analiz ettiği sembolle ilgili güncel haber başlıklarını Google News'ten çeker (`news.py`, API anahtarı gerekmez) ve bunları AI'ın analizine ek bağlam olarak verir. Haberler teknik verilerle çelişirse teknik veri her zaman önceliklidir; haberin analize etkisi varsa sonuç kartında **📰 Haber etkisi** satırında görünür.

- `NEWS_ENABLED` (`.env`) — bot açılışta haber okumanın açık mı kapalı mı başlayacağını belirler.
- `/haber` — mevcut durumu gösterir.
- `/haber ac` / `/haber kapat` — çalışırken açar/kapatır (kalıcı değildir, bot yeniden başlayınca `.env`'deki değere döner).
- `/dogruluk` backtest'i haber kullanmaz — geçmiş bir noktayı test ederken bugünün haberini vermek gerçekçi olmaz (veri sızıntısı).

### 🔒 Güvenlik

- `.env` dosyasını **asla** paylaşma veya commit etme; gerçek `TELEGRAM_BOT_TOKEN` ve `LLM_API_KEY` gizli kalmalı (`.gitignore` içinde olduğundan emin ol).
- Repoya yalnızca sahte değerler içeren `.env.example` girer.
- Token'ın sızdıysa BotFather'dan `/revoke` ile yenile.

---

## Çalıştırma

```powershell
.\venv\Scripts\python.exe bot.py
```

Bot açıldıktan sonra Telegram'da:

- **Tek kelime** yaz (`BTC`, `BTC/USDT`) → hızlı teknik analiz kartı
- **Cümleyle konuş** (sohbet modu):
  - _"BTC'nin 3 aylık verisine bak ve bana tahmin yap"_
  - _"ETH günlük trend nasıl, kısa vadede ne bekliyorsun?"_
  - _"SOL son 1 haftada ne yaptı, destek/direnç neresi?"_
- `/analiz ETH` — klasik kart
- Bir **grafik görseli** gönder, caption'a coin adını ya da isteğini yaz
- `/dogruluk BTC 4h` — AI tahminlerinin geçmişteki isabet oranını ölç
- `/haber` — haber okuma açık mı kapalı mı göster; `/haber ac` / `/haber kapat` ile değiştir

Sembol serbest biçim kabul eder: `btc`, `BTCUSDT`, `btc/usdt` → hepsi `BTC/USDT`'ye normalleştirilir (quote verilmezse `USDT` varsayılır). Sohbet modunda süre ifadeleri (`3 aylık`, `son 1 hafta`, `günlük`) uygun mum aralığı ve sayısına otomatik çevrilir.

---

## Test (Telegram gerekmez)

Uçtan uca zinciri (veri → indikatör → AI → mesaj) Telegram olmadan çalıştır:

```powershell
.\venv\Scripts\python.exe test_pipeline.py BTC/USDT
```

Üretilen mesaj `last_message.txt` dosyasına yazılır. Backtest'i ayrıca `test_backtest.py` ile denersin.

---

## Dosya yapısı

```
Kripto Telegram Botu/
├─ bot.py            # Telegram giriş noktası: komutlar, sohbet yönlendirme, erişim kontrolü, rate-limit
├─ intent.py         # serbest metin isteğini {sembol, zaman aralığı, süre, istek} yapar (LLM)
├─ data.py           # ccxt OHLCV çekme + sembol normalleştirme
├─ indicators.py     # saf Python indikatörler (RSI, MACD, EMA, Bollinger, ATR, ADX, Stoch, S/R)
├─ analyzer.py       # OpenAI uyumlu LLM: şemalı analiz + serbest sohbet, persona, retry + yedek model
├─ formatter.py      # JSON analiz → düzenli Telegram mesajı
├─ backtest.py       # geçmiş noktalarda tahmin doğruluğu (/dogruluk)
├─ news.py           # Google News RSS'ten haber başlığı çekme (/haber ile açılıp kapanır)
├─ config.py         # .env + persona.txt yükleme ve doğrulama
├─ persona.txt       # aktif AI kişiliği (persona/ klasöründen seçilip kopyalanır)
├─ persona/          # hazır kişilik şablonları (kisa-net, samimi-arkadas, ...)
├─ test_pipeline.py  # Telegram'sız uçtan uca test
├─ test_backtest.py  # backtest testi
├─ .env.example      # yapılandırma şablonu
└─ requirements.txt  # bağımlılıklar
```

---

## Nasıl çalışıyor (kısaca)

Telegram'dan gelen coin adı `data.normalize_symbol` ile `BASE/QUOTE` biçimine çevrilir, ardından her zaman aralığı için `ccxt` üzerinden OHLCV çekilir. `indicators.multi_timeframe_summary` bu ham veriden tüm göstergeleri saf Python ile hesaplayıp kompakt bir özet çıkarır. Bu özet (ve varsa base64'e çevrilmiş grafik görseli) `analyzer.analyze` ile OpenAI uyumlu bir `chat/completions` isteği olarak gönderilir; `response_format: json_object` ile şemalı yanıt istenir. Geçici hatalarda 3 kez yeniden denenir ve gerekirse `FALLBACK_MODELS` sırasıyla denenir (401/403 gibi kalıcı hatalarda durulur). Dönen JSON `formatter.format_analysis` ile okunabilir bir Telegram mesajına dönüştürülür. Senkron `ccxt`/`requests` çağrıları `asyncio.to_thread` ile ayrı thread'de çalışır, böylece event loop bloklanmaz.


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
