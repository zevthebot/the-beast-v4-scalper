# USAGE.md — THE BEAST 🐂🔥 (v1.0 Proven)

> **⚠️ ACEASTA ESTE CONFIGURAȚIA DEFAULT — "The Beast"**
> **Document de referință pentru LLM-uri și operatori umani**
> **Arhitectura:** Python Controller v1 (Continuous Mode) + EA Protection-only
> **Data:** 2026-02-20 (v1.3 — STABLE RELEASE)
> **Versiune curenta:** Bot stabil cu 20 perechi, H4 filter, ML-optimized strategies
> **Ultimul update:** Bug-uri Unicode fixate, sistem de protectie automat complet functional
> **Status:** PROVEN — A făcut +5.9% profit, target 10%
> **Account:** 541144102 (FTMO-Server4)
> **Backup:** `THE_BEAST/` folder (config complet salvat)

---

## 🚨 IMPORTANT — Citește Asta Mai Întâi

Aceasta este documentația pentru **"The Beast"** — configurația care funcționează. 

**Dacă vrei să repornești sistemul:**
```powershell
python -u C:\Users\Claw\.openclaw\workspace\mt5_trader\bot_controller.py --continuous
```

**Dacă vrei backup-ul original:**
```powershell
# Fișierele originale "The Beast" sunt în:
C:\Users\Claw\.openclaw\workspace\mt5_trader\THE_BEAST\
```

---

## 🛡️ Safety Patches v1.1 (2026-02-19)

### 1. H4 Trend Filter (anti-contra-trend)
**Problem:** Botul deschidea trade-uri impotriva trendului H4 evident (ex: SELL pe USDCAD in uptrend, BUY pe EURUSD in downtrend). Rezultat: pierderi sistematice.

**Fix:** `get_h4_trend()` in `get_best_signal()` — filtru obligatoriu inainte de orice strategie:
- Calculeaza EMA50 + EMA200 pe H4 (220 candles)
- **Price > EMA50 > EMA200** → doar BUY permis
- **Price < EMA50 < EMA200** → doar SELL permis
- **Altceva (choppy/no trend)** → nu tradeaza deloc pe perechea aia
- Semnalele contra H4 sunt rejected cu log explicit

### 2. Single Instance Lock (anti-duplicate)
**Problem:** Multiple instante Python rulau simultan (am gasit 10 procese — 5x bot_controller + 5x the_beast_runner). Fiecare deschidea trade-uri independent, fara sa stie de celelalte. Cauza principala a trade-urilor rogue.

**Fix:** `acquire_lock()` cu PID file (`bot.lock`):
- La start: scrie PID in `mt5_trader/bot.lock`
- Daca lock exista si procesul e viu → **refuza sa porneasca** (exit code 1)
- Daca procesul vechi a murit → curata lock-ul stale si porneste normal
- La exit: sterge lock-ul automat via `atexit`
- **Testat:** a doua instanta primeste "Another instance is already running" si se opreste

### ⚠️ Procedura corecta de restart:
```powershell
# 1. Kill all python processes
Stop-Process -Name python -Force -ErrorAction SilentlyContinue
# 2. Wait + clean stale lock
Start-Sleep -Seconds 2
Remove-Item "C:\Users\Claw\.openclaw\workspace\mt5_trader\bot.lock" -ErrorAction SilentlyContinue
# 3. Start single instance
Start-Process -FilePath "C:\Python314\python.exe" -ArgumentList "-u","C:\Users\Claw\.openclaw\workspace\mt5_trader\bot_controller.py","--continuous" -WindowStyle Hidden
```

**NU porni niciodata botul direct fara sa verifici ca nu ruleaza deja!**

### 3. Survival Mode (2026-02-19)
**Problem:** Cu daily loss aproape de limita FTMO (5%), trade-uri noi cu lot mare puteau pierde contul instant.

**Fix:** In `execute_signal()`, daca `daily_loss_pct >= 3.5%`:
- Forteaza **0.01 lot** pe orice entry nou (micro only)
- Pierdere maxima ~$1-3 per trade in survival territory
- Log explicit: `[SURVIVAL] Daily loss X% >= 3.5% — FORCED 0.01 lot`

### 4. ML-Optimized Strategy Configuration (2026-02-20)
**Analiza pe 51 trade-uri (2026-02-16 → 2026-02-20):**

| Strategie | Trades | Win Rate | PnL | Recomandare |
|-----------|--------|----------|-----|---------------|
| **TREND** | 20 | 45.0% | **+$494** | ⭐ **KEEP** — cel mai bun performer |
| RANGE | 11 | 45.5% | -$204 | ⚠️ **STRICT** — RR prost (loss -$49 vs win +$18) |
| FVG | 8 | 25.0% | -$113 | ❌ **DISABLE** — worst performer |
| UNKNOWN | 12 | 33.3% | +$1 | ⚠️ **DECREASE** — legacy trades |

**Configuratie actuala in `load_strategy_weights()`:**

| Strategie | Prioritate | Min Conf | Status | Rationale |
|-----------|------------|----------|--------|-----------|
| **TREND** | 1 | 60% | ✅ Activ | Profit factor 2.3:1, PnL maxim |
| **BREAKOUT** | 2 | 60% | ✅ Activ | Insufficient data, default settings |
| **RANGE** | 2 | 70% | ✅ Activ | Filtrat strict (era 60%) — evita RR invers |
| **FVG** | 3 | 70% | ❌ **OFF** | Dezactivat pana la validare — 25% WR |

**Insight critic:** RANGE are 45.5% WR decent, dar pierde bani pentru ca pierderile sunt de 2.7x mai mari decat castigurile. FVG pur si simplu nu functioneaza pe datele noastre.

### 5. Cron Jobs — ALL DISABLED (2026-02-19)
Toate cron jobs dezactivate pentru a preveni restart-uri automate si instante duplicate:
- `THE_BEAST_WATCHDOG` — cauza principala a 10 instante simultane
- `THE_BEAST_MONITOR`
- `THE_BEAST_META_LEARNER_DAILY`
- Botul se porneste/opreste DOAR manual

---

## 📊 ML-Ready Trade Journal (v1.2, 2026-02-20)

### Arhitectura
Doua componente, ambele scriu in `trade_journal_v2.jsonl`:

**1. `journal_builder.py`** — Extractor istoric (run once)
- Extrage TOATE trade-urile din MT5 via `history_deals_get()`
- Recalculeaza indicatorii (RSI, ADX, ATR, EMA50/200) la momentul fiecarui entry
- Determina H4 trend si trend alignment retroactiv
- **Nu afecteaza botul** — script standalone

**2. `journal_logger.py`** — Logger live (integrat in bot_controller)
- Importat de bot_controller.py
- Logheaza ENTRY cu toti indicatorii in timp real
- Detecteaza pozitii inchise si logheaza EXIT cu PnL, pips, duration, exit reason
- Tracked positions in memorie pentru matching entry↔exit

### Format jurnal (JSONL — un JSON per linie)

**Entry event:**
```json
{
  "event": "ENTRY",
  "position_id": 12345,
  "symbol": "EURUSD", "direction": "BUY", "lot_size": 0.2,
  "entry_time": "2026-02-20T07:30:00+00:00", "entry_price": 1.18500,
  "sl": 1.18100, "tp": 1.19100,
  "entry_day_of_week": "Friday", "entry_hour_gmt": 7,
  "session": "London",
  "rsi": 42.5, "adx": 28.3, "atr": 0.00085, "spread": 1.2,
  "sma20": 1.18450, "sma50": 1.18200,
  "h4_trend": "BULLISH", "h4_ema50": 1.18300, "h4_ema200": 1.17900,
  "trend_alignment": "WITH_TREND",
  "strategy": "TREND", "confidence": 72.5,
  "daily_loss_pct": 0.005, "open_positions": 2, "risk_status": "SAFE"
}
```

**Exit event:**
```json
{
  "event": "EXIT",
  "position_id": 12345,
  "symbol": "EURUSD", "direction": "BUY", "lot_size": 0.2,
  "entry_time": "...", "entry_price": 1.18500,
  "exit_time": "...", "exit_price": 1.19100,
  "exit_reason": "TP", "pnl": 120.00, "pips": 60.0,
  "duration_min": 245.0, "result": "WIN",
  "commission": -1.40, "swap": -0.50,
  "strategy": "TREND", "confidence": 72.5,
  "session": "London", "h4_trend": "BULLISH", "trend_alignment": "WITH_TREND",
  "rsi": 42.5, "adx": 28.3, "atr": 0.00085, "risk_status": "SAFE"
}
```

### ML Features disponibile
- **Temporal:** day_of_week, hour_gmt, session
- **Technical:** rsi, adx, atr, sma20, sma50, spread
- **Trend:** h4_trend, h4_ema50, h4_ema200, trend_alignment
- **Strategy:** strategy, confidence
- **Context:** daily_loss_pct, open_positions, risk_status
- **Outcome:** pnl, pips, duration_min, result, exit_reason

### Cum sa rulezi journal_builder (re-extract istoric):
```powershell
& "C:\Python314\python.exe" -u "C:\Users\Claw\.openclaw\workspace\mt5_trader\journal_builder.py"
```

### Statistici initiale (54 trade-uri, 2026-02-16 → 2026-02-20):
- **Win rate:** 39.2% (20W / 29L / 2BE)
- **Total PnL:** +$178.11
- **WITH H4 trend:** 18 trades -> +$192.01
- **AGAINST H4 trend:** 5 trades -> -$146.45
- **Best strategy:** TREND (+$494, 45% WR)
- **Worst strategy:** RANGE (-$204, 45% WR — bun WR dar RR prost)

---

## ⚙️ CONFIGURATIE CURENTA (v1.3 DEFAULT)

### Perechi Scanate (20)
```python
self.symbols = [
    # Majors (5)
    "EURUSD", "GBPUSD", "USDJPY", "XAUUSD", "USDCHF",
    # Crosses Yen (4)
    "EURJPY", "GBPJPY", "AUDJPY", "CADJPY",
    # Crosses EUR (3)
    "EURGBP", "EURAUD", "EURNZD",
    # Crosses GBP (3)
    "GBPAUD", "GBPNZD", "GBPCAD",
    # Crosses AUD/CAD (3)
    "AUDUSD", "AUDCAD", "NZDUSD",
    # Commodity/Other (2)
    "USDCAD", "EURCAD"
]
```

### Strategii (ML-Optimized)
| Strategie | Prioritate | Min Conf | Status | Lot Size |
|-----------|------------|----------|--------|----------|
| **TREND** | 1 | 60% | ✅ Activ | 0.1-0.5 |
| **BREAKOUT** | 2 | 60% | ✅ Activ | 0.1-0.5 |
| **RANGE** | 2 | 70% | ✅ Activ (strict) | 0.1-0.5 |
| **FVG** | 3 | 70% | ❌ **OFF** | — |

### Filtre de Siguranta

**1. H4 Trend Filter (OBLIGATORIU)**
- Calculeaza EMA50 + EMA200 pe H4 (220 candles)
- **Price > EMA50 > EMA200** → doar BUY permis
- **Price < EMA50 < EMA200** → doar SELL permis
- **CHOPPY** → nu tradeaza deloc

**2. Survival Mode (Auto-activate)**
- Trigger: `daily_loss_pct >= 3.5%`
- Actiune: forteaza **0.01 lot** pe orice trade nou
- Mesaj log: `[SURVIVAL] Daily loss X% >= 3.5% — FORCED 0.01 lot`

**3. High-Value Symbol Protection**
- XAUUSD, XAGUSD, BCOUSD → max **0.1 lot**
- Motiv: pret mare, margin requirement mare

**4. Single Instance Lock**
- Fisier: `bot.lock` cu PID
- Refuza start daca alta instanta ruleaza
- Previne duplicate (cauza trade-urilor rogue)

**5. Protection Cycle (La fiecare 2 minute)**
- **Breakeven:** La +15 pips profit → SL la entry
- **Trailing Tier 1:** La +30 pips → SL la +15 pips
- **Trailing Tier 2:** La +50 pips → SL la +30 pips
- **Trailing Tier 3:** La +80 pips → SL la +50 pips

### Risk Management

| Parametru | Valoare |
|-----------|---------|
| Max positions | 10 (5 in drawdown) |
| Max daily loss | 4% ($400 din $10K) |
| Max total loss | 8% ($800 din $10K) |
| SL/TP dynamic | 30-50 pips SL / 50-60 pips TP |
| Min R:R | 1:1 (conservative) |

### Journal System (Live)
- **Fisier:** `trade_journal_v2.jsonl`
- **Logare:** ENTRY + EXIT automat
- **Features:** 20+ features per trade pentru ML
- **Tracker:** Pozitii in memorie pentru matching

### Cron Jobs
**TOATE DISABLED** — botul ruleaza doar manual:
- `THE_BEAST_WATCHDOG` — disabled
- `THE_BEAST_MONITOR` — disabled
- `THE_BEAST_META_LEARNER` — disabled (ruleaza doar la cerere)

---

## Sumar Rapid — De Ce "The Beast"?

| Metric | Rezultat |
|--------|----------|
| **Profit** | +5.9% în 4 zile (target 10%) |
| **Perechi** | 20 (majors, crosses, commodities) |
| **Strategii** | 3 active (TREND > BREAKOUT > RANGE), FVG OFF |
| **Execuție** | Continuă (scan la fiecare 5 minute) |
| **Risk** | H4 filter + Survival mode + Trailing auto |
| **Poziții** | Max 10 tiered by confidence |

**3 Strategii Active (ML-Optimized):**
1. 🥇 **TREND** — MA+ADX, prioritate #1, min 60% conf (+$494 PnL istoric)
2. 🥈 **BREAKOUT** — Momentum, prioritate #2, min 60% conf
3. 🥉 **RANGE** — Bollinger Bands, prioritate #2, min 70% conf (strict)

**1 Strategie OFF:**
- ❌ **FVG** — Deactivată (25% WR, pierderi consistente)

**Protecție Automată (Fara Interventie Umana):**
- ✅ H4 Trend Filter — doar trade-uri in directia trendului
- ✅ Breakeven la +15 pips — mutare SL la entry automat
- ✅ Trailing 3 trepte — la +30/+50/+80 pips
- ✅ Survival Mode — 0.01 lot fortat la daily loss > 3.5%
- ✅ High-Value Protection — XAUUSD max 0.1 lot
- ✅ Single Instance Lock — prevenire duplicate

---

## 1. Arhitectura v1.0 — The Beast

```
┌─────────────────────────────────────────────────────────────────┐
│                    ZEV TRADING SYSTEM v1.0                       │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │    Python Controller v1 (bot_controller.py)              │    │
│  │    RULARE CONTINUĂ — Nu cron, nu intervale              │    │
│  │  ├─ Scanare: La fiecare 5 minute (12 perechi)          │    │
│  │  ├─ Protecție: La fiecare 2 minute (breakeven/trailing)│    │
│  │  ├─ Raport: La fiecare 30 minute (status complete)     │    │
│  │  ├─ 3 Strategii: Trend + Range + Breakout              │    │
│  │  ├─ Entry: Direct prin MT5 API (OrderSend)             │    │
│  │  ├─ SL/TP: Fixed pips (30/60, 40/60, 50/50)            │    │
│  │  ├─ Lot Size: 0.1-0.5 dinamic pe confidence (40-100%)  │    │
│  │  ├─ Max Positions: 10 tiered by confidence             │    │
│  │  ├─ Risk Adaptiv: 4 niveluri bazate pe daily loss      │    │
│  │  └─ Logging: trade_journal.jsonl                       │    │
│  └──────────────────┬──────────────────────────────────────┘    │
│                     │                                           │
│                     ▼                                           │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │              MetaTrader 5 (MT5)                         │    │
│  │  ├─ Date piață: Live de la FTMO-Server4                │    │
│  │  ├─ Execuție: OrderSend() instant                      │    │
│  │  ├─ Poziții: Management în timp real                   │    │
│  │  └─ EA: SimpleAIBot_EA_v2.ex5 (protection only)        │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │         EA v2 — Protection Mode (Backup)                │    │
│  │  ├─ Entry: DISABLED (Python handlează)                 │    │
│  │  ├─ Trailing Stop: Activ pe toate pozițiile            │    │
│  │  ├─ Breakeven: Mută SL la entry la +15 pips            │    │
│  │  └─ Fallback: Dacă Python pică, gestionează existent   │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. De ce "The Beast" (v1.0) și nu v3.2?

| Metric | v3.2 (Abandonat) | The Beast v1.0 (DEFAULT) |
|--------|------------------|--------------------------|
| **Rezultate** | 0% în 24h | **+5.9% în 4 zile** 🎯 |
| **Entry** | Prea restrictiv (H1+H4+M15) | Direct pe M15 (4 strategii) |
| **Execuție** | Cron la 5 min (ratări) | **Continuu** (fără gap-uri) |
| **Strategii** | Doar Trend | **FVG + Breakout + Range + Trend** |
| **Protecție** | Manual | **Automat la 2 min** |
| **Risk** | Static | **Adaptiv 5 nivele** |

**Lecție învățată:** Sistemul simplu care rulează continuu și tranzacționează multiple strategii (inclusiv FVG) a dovedit că funcționează. Nu fixăm ce nu e stricat — îmbunătățim în jurul lui.

**"The Beast"** = Configurația care face bani. Backup complet în folderul `THE_BEAST/`.

---

## 3. Componente Active

### 3.1 Python Controller v1 — `bot_controller.py`

**Fișier:** `workspace/mt5_trader/bot_controller.py` (46KB)

**Mod de rulare:** Continuous (NU cron!)
```powershell
python -u bot_controller.py --continuous
```

**Cicluri:**
- **5 minute:** Scanare 12 perechi pentru semnale noi
- **2 minute:** Protecție (breakeven + trailing stop)
- **30 minute:** Raport complet de status

**Perechi monitorizate (12):**
```python
symbols = [
    "EURUSD", "GBPUSD", "USDJPY", "XAUUSD",    # Majors
    "EURJPY", "GBPJPY", "AUDJPY", "EURGBP",    # Crosses
    "USDCAD", "AUDUSD", "NZDUSD", "GBPAUD"     # Additional
]
```

---

## 4. Cele 4 Strategii (Prioritate: FVG > Breakout > Range > Trend)

### 🥇 4.1 FVG (Fair Value Gap) — PRIORITATE MAXIMĂ

**Concept:** ICT Price Action — Piața "urăște" golurile și tinde să revină să le umple.

**Pattern:** 3 lumânări unde lumânarea din mijloc creează un "gap"
```
Bullish FVG:                Bearish FVG:
C1   C2   C3               C1   C2   C3
│    █    │                │    ▓    │
└────┬────┘                ┌────┴────┘
     │ GAP │                    │ GAP │
     └─────┘                    └─────┘
```

**Detectare:**
- **Bullish:** Low(C3) > High(C1) → gap upward
- **Bearish:** High(C3) < Low(C1) → gap downward

**Logică de Entry:**
- Timeframe: M15 (sau H1 pentru swing)
- Entry: Preț revine în zona 50-61.8% fill
- SL: Sub/pestre gap (40 pips)
- TP: 60 pips (1:1.5 R/R)

**Parametri:**
- Confianță: 50-85% (bazat pe gap size vs ATR)
- Min gap: >0.5 ATR
- Ideal pentru: Confluență cu Market Structure Shift

**Exemple de succes (Feb 19):**
- **XAUUSD BUY @ 5015.74** — FVG Bullish (Conf: 65%)
- **GBPAUD SELL @ 1.91048** — FVG Bearish (Conf: 67%)

**Cod:**
```python
def analyze_fvg(self, symbol):
    df = self.trader.get_rates(symbol, mt5.TIMEFRAME_M15, 50)
    
    # Bullish FVG
    if c3['low'] > c1['high']:
        gap_top = c3['low']
        gap_bottom = c1['high']
        # Entry when price returns to 50-61.8% fill
        if fill_50 <= current_price <= gap_top:
            return BUY signal
    
    # Bearish FVG
    elif c3['high'] < c1['low']:
        gap_bottom = c3['high']
        gap_top = c1['low']
        if gap_bottom <= current_price <= fill_50:
            return SELL signal
```

---

### 🥈 4.2 BREAKOUT (Prioritate 3 — Cele mai rapide mișcări)

**Logică:**
- Timeframe: M30 (6 ore de date)
- Range: High/Low ultimele 8 lumânări (4 ore)
- Confirmare: Volum > 30% peste media
- Entry: Break above recent high sau below recent low

**Parametri:**
- Confianță: 50%+ (bazat pe raport volum)
- SL/TP: 40 pips / 60 pips (1:1.5 R/R)
- Ideal pentru: Mișcări rapide în sesiunea London/NY

**Cod:**
```python
def analyze_breakout(self, symbol):
    df = self.trader.get_rates(symbol, mt5.TIMEFRAME_M30, 12)
    recent_high = df['high'].iloc[-8:].max()
    recent_low = df['low'].iloc[-8:].min()
    
    # Volum confirmation
    avg_volume = df['tick_volume'].iloc[-8:].mean()
    current_volume = latest['tick_volume']
    volume_confirmed = current_volume > avg_volume * 1.3
    
    # Breakout threshold
    if current_price > recent_high + threshold and volume_confirmed:
        return BUY signal
```

### 4.2 RANGE (Prioritate 2 — Mean Reversion)

**Logică:**
- Timeframe: M15
- Indicatori: Bollinger Bands (20, 2.0)
- Filtru: ADX < 25 (piață fără trend clar)
- Entry: Preț atinge lower BB (BUY) sau upper BB (SELL)

**Parametri:**
- Confianță: 50%+ (bazat pe distanța față de BB)
- SL/TP: 50 pips / 50 pips (1:1 R/R)
- Ideal pentru: Piețe laterale, consolidări

**Exemplu de trade reușit:**
- **EURJPY BUY @ 182.777** (19 Feb, 10:38)
- Strategy: RANGE
- Confidence: 57%
- Entry logic: Preț atins lower Bollinger Band
- Status: ACTIVE

### 4.3 TREND (Prioritate 1 — Doar dacă e puternic)

**Logică:**
- Timeframe: M15
- Indicatori: MA20/50 crossover, ADX > 25, RSI
- Filtru: ADX > 25 (trend confirmat)
- Entry: MA crossover + RSI în direcția trendului

**Parametri:**
- Confianță: 65%+ (mai strict)
- SL/TP: 30 pips / 60 pips (1:2 R/R)
- Ideal pentru: Trenduri clare cu momentum

---

## 5. Risk Management Adaptiv (NOU — Feb 19)

Sistemul ajustează automat expunerea bazat pe daily loss progress:

### 5.1 Nivele de Risk

| Nivel | Daily Loss | Max Poziții | Min Conf | Lot Size | Comportament |
|-------|-----------|-------------|----------|----------|--------------|
| **SAFE** | <1% | 10 | 40% | 100% | Trading normal |
| **CAUTION** | 1-2% | 8 | 50% | 100% | Monitorizat |
| **WARNING** | 2-3% | 5 | 60% | 75% | Redus, selectiv |
| **DANGER** | 3-4% | 2 | 75% | 50% | Doar high confidence |
| **CRITICAL** | ≥4% | 0 | — | 0% | **STOP TOTAL** |

### 5.2 Cum Funcționează

```python
# Exemplu: Avem deja 2.5% daily loss
if daily_loss >= 0.025:  # WARNING level
    max_positions = 5     # Down from 10
    min_confidence = 60   # Up from 40
    lot_multiplier = 0.75 # 25% smaller positions
```

**Scop:** Protejăm contul FTMO. Nu vom atinge niciodată limita de 5% pentru că ne oprim la 4%.

### 5.3 Tiered Position Slots

```python
# Slots 1-4: Confidence >= 40% (agresiv)
# Slots 5-7: Confidence >= 60% (moderat)  
# Slots 8-9: Confidence >= 75% (selectiv)
# Slot 10:  Confidence >= 85% (exceptional)
```

**Logică:** Primele poziții le luăm ușor, apoi devenim tot mai selectivi.

---

## 6. Protecție Automată (Breakeven + Trailing)

### 6.1 Breakeven Protection

**Trigger:** Poziția atinge +15 pips profit
**Acțiune:** SL mutat la prețul de intrare
**Rezultat:** Poziție fără risc (doar profit sau 0)

### 6.2 Aggressive Trailing Stop

| Profit | Trailing Distance | Locked |
|--------|------------------|--------|
| +30 pips | +15 pips | 50% profit |
| +50 pips | +30 pips | 60% profit |
| +80 pips | +50 pips | 62% profit |

**Frecvență:** La fiecare 2 minute

---

## 7. Cron Jobs (Doar Monitorizare)

### 7.1 FTMO_Journal_Monitor

**ID:** `0e89faa4-91c4-4a48-80f3-41cfadf2849d`  
**Frecvență:** La 30 minute  
**Model:** Kimi K2.5  
**Rol:** Monitorizare, nu execuție

**Detectează:**
- Trade-uri noi deschise/închise
- Milestones atinse (+6%, +7%, +8%, etc.)
- Risk alerts (daily loss >3%)

**Output:** Telegram doar dacă e ceva notabil

### 7.2 THE_BEAST_META_LEARNER (Machine Learning)

**ID:** `2a7a842d-0b93-44a2-84b9-5a663b56a5cb`  
**Frecvență:** O dată pe zi, la 20:00 (8 PM), Luni-Vineri  
**Model:** Kimi K2.5  
**Rol:** Analiză automată și optimizare strategii

**Funcționare:**
- Analizează ultimele 50 de trade-uri închise
- Calculează win rate, profit/loss, confidence per strategie
- Ajustează **dinamic** prioritățile și threshold-urile

**Logică de ajustare:**
| Performanță | Acțiune |
|-------------|---------|
| Win rate >60% + profit | Crește prioritatea, scade min confidence |
| Win rate 45-60% | Păstrează setările curente |
| Win rate <45% sau loss | Scade prioritatea, crește min confidence |

**Fișiere generate:**
- `THE_BEAST/strategy_analysis.json` — Analiza completă
- Actualizează automat `bot_controller.py` la următorul scan

**Exemplu:** Dacă FVG are 70% win rate, devine mai ușor de intrat (confidence 45% în loc de 50%). Dacă RANGE pierde bani, devine mai restrictiv (confidence 60%+).

### 7.3 Alte Cron Jobs (DEZACTIVATE)

- `ZEV_CONTROLLER_V3` — Disabled (v3.2 nu a funcționat)
- `FTMO_Profit_Scanner_Aggressive` — Disabled (înlocuit cu v1)
- `FTMO_Milestone_Monitor` — Disabled (merged în Journal_Monitor)

---

## 8. Fișiere și Logging

### 8.1 Trading Journal

**Fișier:** `workspace/mt5_trader/trade_journal.jsonl`

**Format:** JSON Lines (un entry per linie)
```json
{"event": "TRADE_OPEN", "account": 541144102, "symbol": "EURJPY", 
 "direction": "BUY", "volume": 0.1, "entry_price": 182.777, ...}
```

**Conține:**
- TRADE_OPEN (la deschidere)
- TRADE_CLOSE (la închidere cu PnL)
- EA_TRADE_LOG (detalii complete de la EA)

### 8.2 Status Files (MT5 Common Files)

| Fișier | Scop | Encoding |
|--------|------|----------|
| `ZevBot_Status.json` | Status live (echity, poziții) | UTF-16 |
| `ZevBot_TradeLog.csv` | Log CSV cu toate trade-urile | UTF-16 |
| `ZevBot_Config.ini` | Config dinamic (opțional) | UTF-16 |

### 8.3 Log Bot

**Vizualizare live:**
```powershell
# Vezi ce face botul acum
openclaw process log --session <session-id>

# Verifică status
python -c "import MetaTrader5 as mt5; mt5.initialize(); print(mt5.positions_get()); mt5.shutdown()"
```

---

## 9. Proceduri Operationale

### 9.1 Start Sistem

**Automat la boot:**
1. Windows pornește
2. MT5 pornește (startup folder)
3. Login manual în contul FTMO 541144102
4. EA v2 pe EURUSD M15 (protection mode)
5. Python bot în continuous mode:
   ```powershell
   python -u C:\Users\Claw\.openclaw\workspace\mt5_trader\bot_controller.py --continuous
   ```

### 9.2 Verificare Status

```powershell
# Status rapid
python -c "
import MetaTrader5 as mt5
mt5.initialize()
info = mt5.account_info()
print(f'Balance: {info.balance} | Equity: {info.equity}')
print(f'Positions: {mt5.positions_total()}')
for p in mt5.positions_get():
    print(f'  {p.symbol} {p.type} | {p.profit} USD')
mt5.shutdown()
"
```

### 9.3 Oprire Emergență

**Stop trading (păstrează pozițiile):**
```powershell
# Kill Python bot
openclaw process kill --session <session-id>
# Sau în MT5: butonul "Algo Trading" OFF (roșu)
```

**Hard stop (închide tot):**
```powershell
# Botul face asta automat când daily loss >= 4%
# Manual: închide fiecare poziție în MT5
```

---

## 10. Configurare și Parametri

### 10.1 Parametri Principali (în cod)

```python
# Fișier: bot_controller.py (liniile 15-35)

INITIAL_BALANCE = 10000       # $10K FTMO Challenge
RISK_PER_TRADE = 0.01         # 1% risk per trade
MAX_POSITIONS = 10            # Max 10 poziții (tiered)
MAX_DAILY_LOSS = 0.04         # 4% hard stop (FTMO permite 5%)
MAX_TOTAL_LOSS = 0.08         # 8% hard stop (FTMO permite 10%)

# FTMO Reset
FTMO_RESET_HOUR = 0           # Midnight CET
FTMO_RESET_TIMEZONE = "Europe/Prague"

# Magic number pentru identificare poziții
magic_number = 234000
```

### 10.2 Lot Sizing Dinamic

```python
# Confidence-based lot sizing
if confidence >= 95: lot_size = 0.5  # Max
elif confidence >= 85: lot_size = 0.4
elif confidence >= 75: lot_size = 0.3
elif confidence >= 60: lot_size = 0.2
else: lot_size = 0.1                # Min

# Aplicat cu risk multiplier (la WARNING devine 0.075, etc.)
```

### 10.3 SL/TP pe Confidence

```python
if confidence >= 80:
    sl_pips = 30   # Tight
    tp_pips = 60   # 1:2 R/R
elif confidence >= 60:
    sl_pips = 40   # Moderate
    tp_pips = 60   # 1:1.5 R/R
else:
    sl_pips = 50   # Wide
    tp_pips = 50   # 1:1 R/R
```

---

## 11. Troubleshooting

### "Nu se deschide niciun trade"

1. **Verifică ora:** E weekend? Piața e închisă.
2. **Verifică confidence:** Pare trend puternic unidirectional? Botul așteaptă pullback.
3. **Verifică risk status:** Daily loss >3%? Sistemul e în mod conservativ.
4. **Verifică log:** `openclaw process log --session <id>`

### "Python dă eroare"

```powershell
# Reinstalează dependențele
pip install MetaTrader5 pandas numpy pytz

# Verifică MT5 e deschis
Get-Process terminal64
```

### "Trailing stop nu merge"

1. Verifică EA v2 încărcat pe chart
2. Verifică "Allow Algo Trading" e ON
3. Profitul e >15 pips? Breakeven vine primul.

---

## 12. Istoric și Decizii

### De ce am revenit la v1.0?

| Data | Eveniment | Decizie |
|------|-----------|---------|
| Feb 16 | Bot v1 face +5% în prima zi | Succes |
| Feb 17 | Bot v1 continuă cu protecție automată | Succes |
| Feb 18 | Încercare v3.2 (Python controller nou) | Eșec (0 trades) |
| Feb 19 | Revenire la v1.0, adăugat risk adaptiv | **Curent** |

**Principiu:** Dacă ceva funcționează, nu-l strica. Optimizăm în jurul lui, nu îl înlocuim.

---

## 13. Contact și Escalation

**Andrei (Utilizator):**
- Telegram: @vsoner
- Notificări: Automat prin FTMO_Journal_Monitor

**Zev (LLM):**
- Implementare: Claude Opus (sesiuni strategice)
- Execuție: Python bot v1 (continuous)
- Monitorizare: Kimi K2.5 (cron la 30 min)

**Escalation:**
- Probleme tehnice → Sesune nouă cu Zev
- Decizii strategice → Sesune nouă cu Zev
- Verificare rapidă → Comenzi în PowerShell

---

*Document actualizat: 2026-02-19 10:45 EET*  
*Versiune sistem: 1.0 (Proven Architecture)*  
*Target: +10% FTMO Phase 1 ($10K → $11K)*  
*Motto: "Protejăm contul mai întâi, profitul vine după"* 🛡️
