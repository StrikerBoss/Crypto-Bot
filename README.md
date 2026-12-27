# krypto_bot
Asynchroniczny bot tradingowy łączy pobieranie danych rynkowych z Bybit i CoinGecko, analizę techniczną oraz wysyłkę komunikatów i interakcji w Telegramie.
> Source: F:bot_signaler.py†L3-L114
> Source: F:krypto_bot/watchlist.py†L37-L123

## Spis treści
- [Architektura (mermaid)](#architektura-mermaid)
- [Możliwości i funkcje (Capabilities)](#możliwości-i-funkcje-capabilities)
- [Publiczne API / Punkty wejścia](#publiczne-api--punkty-wejścia)
- [Konfiguracja i środowisko](#konfiguracja-i-środowisko)
- [Instalacja i szybki start](#instalacja-i-szybki-start)
- [Przepływy pracy (Sposoby pracy)](#przepływy-pracy-sposoby-pracy)
- [Testy i jakość](#testy-i-jakość)
- [Integracje i zewnętrzne usługi](#integracje-i-zewnętrzne-usługi)
- [Ograniczenia i znane problemy](#ograniczenia-i-znane-problemy)
- [Roadmap / TODO](#roadmap--todo)
- [Załączniki](#załączniki)
- [Słownik pojęć](#słownik-pojęć)
- [Luki informacyjne](#luki-informacyjne)

## Architektura (mermaid)
```mermaid
flowchart TD
    Bot[bot_signaler.py] --> Settings[wladek_bot.settings]
    Bot --> Watchlist[wladek_bot.watchlist]
    Bot --> Utils[utils.py]
    Bot --> Filters[filters.SignalFilter]
    Bot --> Risk[risk_filters.py]
    Bot --> Helpers[helpers.WinrateLogger]
    Bot --> Diag[diagnostics.py]
    Bot --> Telegram[(Telegram Bot)]
    TradeMgr[trade_manager.py] --> Utils
    TradeMgr --> Risk
    TradeMgr --> Helpers
    Diag --> Utils
    Watchlist -->|HTTP| Bybit[(Bybit API)]
    Watchlist -->|HTTP| CoinGecko[(CoinGecko API)]
    Utils -->|REST| Bybit
```
> Source: F:bot_signaler.py†L24-L114
> Source: F:bot_signaler.py†L961-L1112
> Source: F:trade_manager.py†L19-L188
> Source: F:krypto_bot/watchlist.py†L16-L123
> Source: F:utils.py†L7-L219
> Source: F:risk_filters.py†L5-L441
> Source: F:helpers.py†L11-L69
> Source: F:diagnostics.py†L24-L87

## Możliwości i funkcje (Capabilities)
- **Budowanie i odświeżanie listy instrumentów.** `load_symbols` umożliwia korzystanie z domyślnej listy, a przy ustawieniu `WATCHLIST_FETCH_REMOTE` lub jawnego parametru pobiera listy z Bybit i CoinGecko, które następnie może cyklicznie aktualizować `auto_update_watchlist`.
  > Source: F:krypto_bot/watchlist.py†L37-L123
  > Source: F:bot_signaler.py†L81-L99
- **Asynchroniczna detekcja sygnałów tradingowych.** `detect_signal` wybiera istniejące sygnały zależnie od reżimu rynku: w trendzie wymaga zgodności kierunku i potwierdzeń momentum oraz price action, a w konsolidacji wymaga sygnału RSI zgodnego z większością dostępnych potwierdzeń kierunku. Nie generuje sygnałów przy nieznanym reżimie, nieprawidłowym OHLCV, obrocie dobowym poniżej 1 mln USDT lub ATR poza zakresem 0,2–8%; przy nieobliczalnym ATR sygnał jest pomijany zamiast użycia stałego TP/SL. Brak danych OI nie stanowi kierunkowego potwierdzenia. Wspólny próg szacowanego zysku wynosi 8 USD, a filtr i raport używają tych samych poziomów ATR TP/SL.
  > Source: F:bot_signaler.py†L571-L660
  > Source: F:krypto_bot/strategy.py†L1-L57
- **Generowanie raportów i wiadomości Telegram.** `process_symbol` tworzy raporty tekstowe i wykresy świecowe, a `send_signal` publikuje je z dynamiczną klawiaturą reakcji.
  > Source: F:bot_signaler.py†L1007-L1155
  > Source: F:bot_signaler.py†L961-L1000
- **Obsługa komend operatorskich.** Komendy `/check`, `/positions` i `/winrate` udostępniają diagnostykę, raport pozycji i indywidualne dzienne statystyki odpowiadające w tym samym czacie.
  > Source: F:bot_signaler.py†L1716-L1725
  > Source: F:bot_signaler.py†L1992-L2070
- **Indywidualne statystyki sygnałów.** `UserTradeStats` zapisuje przyjęte sygnały dla każdego użytkownika, rozlicza wynik po dotknięciu TP/SL na świecach i udostępnia dzienny winrate według Europe/Berlin. To symulacja po poziomach sygnału, nie potwierdzenie wykonania zlecenia na giełdzie.
  > Source: F:bot_signaler.py†L926-L955
  > Source: F:helpers.py†L11-L53
- **Alternatywny menedżer pozycji.** `trade_manager.signal_loop` i `trade_manager.check_positions_loop` oferują lekką pętlę monitorującą, korzystającą z tych samych filtrów ryzyka i trailing stopów.
  > Source: F:trade_manager.py†L49-L190

## Publiczne API / Punkty wejścia
### Uruchamianie aplikacji
- `python bot_signaler.py` — startuje funkcję `main`, która rejestruje komendy, wysyła powitanie i uruchamia równolegle polling Telegrama wraz z pętlą wyszukiwania sygnałów.
  > Source: F:bot_signaler.py†L2087-L2104

### Komendy i interakcje Telegram (aiogram)
- `/check` — odpowiada wynikiem `check_coingecko` i `check_bybit` (symbol BTCUSDT) oraz komunikatem o gotowości bota.
  > Source: F:bot_signaler.py†L1716-L1722
  > Source: F:diagnostics.py†L24-L87
- `/positions` — wysyła raport z `generate_positions_report`, który próbuje pobrać ostatnie ceny dla każdej pozycji.
  > Source: F:bot_signaler.py†L1311-L1336
  > Source: F:bot_signaler.py†L1992-L1995
- `/winrate` — zwraca wywołującemu dzienny winrate, liczbę wygranych/przegranych i aktualnie śledzonych sygnałów w tym samym czacie.
- Callbacki `accept_*` / `reject_*` / `skip_*` — zapisują decyzję osobno dla każdego użytkownika; tylko `accept_*` włącza sygnał do jego statystyk.

### Moduły konfiguracyjne i narzędziowe
- `wladek_bot.settings.Settings` — ładuje `TELEGRAM_BOT_TOKEN` i `TELEGRAM_CHAT_ID` z pliku `.env` lub środowiska, z pamięci podręcznej poprzez `get_settings()`.
  > Source: F:krypto_bot/settings.py†L1-L28
- `wladek_bot.watchlist` — dostarcza funkcje `_normalize_symbols`, `get_all_symbols_from_bybit`, `get_all_symbols_from_coingecko`, `build_watchlist` oraz `load_symbols`, a także krotki `SYMBOLS`/`WATCHLIST` dla innych modułów.
  > Source: F:krypto_bot/watchlist.py†L18-L123
- `utils.get_klines(symbol, interval="15", limit=200)` — pobiera i czyści świeczki z Bybit (z obsługą resamplingu i minimalnej liczby świec). `compute_atr` i `regime_ok` udostępniają metryki potrzebne filtrom.
  > Source: F:utils.py†L15-L219
- `bybit_intervals.bybit_interval_to_pandas_rule(interval)` — mapuje interwały REST Bybit na reguły `pandas` (rzuca `ValueError` przy niepoprawnych wartościach).
  > Source: F:bybit_intervals.py†L18-L55
- `risk_filters` — pakiet filtrów i kalkulatorów: `safe_get_klines`, `profitability_filter`, `ema100_filter`, `pass_filters`, `calculate_tp_sl*`, `update_trailing_sl`, `calculate_trade_params`.
  > Source: F:risk_filters.py†L89-L441
- `helpers.WinrateLogger` — prosty rejestrator wygranych/przegranych, `pass_filters_simple` oraz `update_trailing_sl` (wersja bez dodatkowych parametrów).
  > Source: F:helpers.py†L11-L69
- `diagnostics.check_coingecko` / `check_bybit` — testują dostępność API z przyjaznymi komunikatami emoji.
  > Source: F:diagnostics.py†L24-L87
- `trade_manager` — eksponuje `check_positions_loop`, `signal_loop` oraz `get_current_price` dla alternatywnego zarządzania pozycjami.
  > Source: F:trade_manager.py†L42-L190

## Konfiguracja i środowisko
- **Minimalna wersja Pythona:** 3.11.
  > Source: F:pyproject.toml†L1-L23
- **Zależności runtime:** `aiogram`, `pandas`, `numpy`, `matplotlib`, `ta`, `requests`, `pydantic`, `pydantic-settings`.
  > Source: F:pyproject.toml†L1-L23
- **Zależności deweloperskie:** `pytest`, `pytest-asyncio` (opcjonalna grupa `dev`).
  > Source: F:pyproject.toml†L15-L23
- **Kluczowe zmienne środowiskowe:**
  - `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` – dane logowania do Telegrama.
    > Source: F:krypto_bot/settings.py†L11-L28
  - `TIMEFRAME`, `CHECK_INTERVAL`, `SLEEP_BETWEEN_SYMBOLS`, `MAX_SYMBOLS_PER_CYCLE` – kontrolują interwał analiz i tempo pętli.
    > Source: F:bot_signaler.py†L69-L103
  - `WATCHLIST_FETCH_REMOTE` – decyduje o odświeżaniu listy instrumentów z sieci.
    > Source: F:krypto_bot/watchlist.py†L88-L108
- **Pliki artefaktów:** log sygnałów `signals_log.json`, historia `history.json`, statystyki `winrate_log.json` oraz dziennik pozycji w pamięci (`current_positions`).
  > Source: F:bot_signaler.py†L53-L133
  > Source: F:helpers.py†L11-L53

## Instalacja i szybki start
### Wariant Python
```bash
# tworzy i aktywuje środowisko wirtualne
python -m venv .venv && source .venv/bin/activate
# aktualizuje instalator i instaluje pakiet wraz z zależnościami
pip install -U pip && pip install .
# (opcjonalnie) doinstalowuje narzędzia deweloperskie
pip install .[dev]
# uruchamia bota sygnałowego (polling Telegrama i pętla sygnałów)
python bot_signaler.py
```
> Source: F:pyproject.toml†L1-L23
> Source: F:bot_signaler.py†L2087-L2104

### Wariant Node
Repozytorium nie zawiera konfiguracji Node.js ani menedżera pakietów frontendowych – brak odpowiednich skryptów startowych.
> Source: F:pyproject.toml†L1-L23

### Windows (skrypty wsadowe)
- `run_bot.bat` — uruchamia `bot_signaler.py` w interpreterze systemowym.
  > Source: F:run_bot.bat†L1-L5
- `stop_bot.bat` — próbuje zakończyć proces `pythonw.exe`.
  > Source: F:stop_bot.bat†L1-L7

## Przepływy pracy (Sposoby pracy)
- **Codzienna aktualizacja watchlisty.** `auto_update_watchlist` w pętli dobowej próbuje pobrać nowe symbole i aktualizuje pamięć podręczną.
  > Source: F:bot_signaler.py†L86-L99
- **Ciągłe skanowanie rynku.** `check_signals_loop` iteruje po `SYMBOLS`, pobiera świeczki, wywołuje `detect_signal`, oblicza parametry transakcji i wysyła sygnały Telegram.
  > Source: F:bot_signaler.py†L665-L721
- **Obsługa pojedynczego instrumentu.** `process_symbol` (dla głównych i skalpingowych interwałów) tworzy wykres, raport tekstowy i zapisuje sygnał w `recent_signals` przed wysłaniem do Telegrama.
  > Source: F:bot_signaler.py†L1007-L1155
- **Reakcje użytkowników.** `handle_channel_signal` zapisuje decyzje użytkowników oraz – po akceptacji – wylicza parametry pozycji i loguje ją.
  > Source: F:bot_signaler.py†L1162-L1205
  > Source: F:bot_signaler.py†L2031-L2064
- **Monitoring otwartych pozycji.** `check_positions_loop` (w obu modułach) okresowo odczytuje świeczki, aktualizuje trailing stop, raportuje zamknięcia i statystyki.
  > Source: F:bot_signaler.py†L1342-L1497
  > Source: F:trade_manager.py†L49-L144
- **Diagnostyka na żądanie.** Komenda `/check` wykorzystuje `diagnostics` do szybkiej walidacji zewnętrznych usług.
  > Source: F:bot_signaler.py†L1716-L1722
  > Source: F:diagnostics.py†L24-L87

## Testy i jakość
- Testy jednostkowe obejmują konwersje interwałów, diagnostykę API oraz logikę `utils` i integrację `trade_manager`. Uruchamiane poleceniem `pytest`.
  > Source: F:tests/test_bybit_intervals.py†L1-L24
  > Source: F:tests/test_diagnostics.py†L1-L103
  > Source: F:tests/test_utils.py†L1-L115
  > Source: F:tests/test_trade_manager_import.py†L1-L6
- Repozytorium nie zawiera konfiguracji lintów ani formatowania – brak dedykowanych poleceń kontroli jakości.
  > Source: F:pyproject.toml†L1-L23

## Integracje i zewnętrzne usługi
- **Bybit REST API:** pobieranie instrumentów, świec, open interest, funding, wolumenów oraz tickera diagnostycznego. Zmiana OI klasyfikowana jest po dwóch ostatnich próbkach API.
  > Source: F:wladek_bot/watchlist.py†L37-L79
  > Source: F:utils.py†L15-L78
  > Source: F:risk_filters.py†L19-L63
  > Source: F:bot_signaler.py†L138-L207
  > Source: F:diagnostics.py†L49-L87
- **CoinGecko API:** synchronizacja listy symboli i diagnostyka `/check`.
  > Source: F:wladek_bot/watchlist.py†L68-L79
  > Source: F:bot_signaler.py†L218-L227
  > Source: F:diagnostics.py†L24-L47
- **Telegram Bot API (aiogram):** rejestracja routera, obsługa wiadomości, wysyłka zdjęć i dynamicznych klawiatur.
  > Source: F:bot_signaler.py†L16-L100
  > Source: F:bot_signaler.py†L961-L1000
  > Source: F:bot_signaler.py†L1716-L2069

## Ograniczenia i znane problemy
- `send_signal` zapisuje w `channel_signals` jedynie tekst wiadomości, natomiast `handle_channel_signal` oczekuje tam słownika z kluczami `symbol`, `entry`, `TP`, `SL`, co uniemożliwia poprawne otwieranie pozycji po akceptacji.
  > Source: F:bot_signaler.py†L961-L1000
  > Source: F:bot_signaler.py†L2031-L2064
- `generate_signal_report` wywołuje `calculate_trade_params` bez przekazania ceny docelowej TP, co łamie deklarowaną sygnaturę tej funkcji.
  > Source: F:bot_signaler.py†L1265-L1280
  > Source: F:risk_filters.py†L412-L441
- `generate_positions_report` odwołuje się do `get_candles`, która nie istnieje w projekcie, przez co raport pozycji nie może działać.
  > Source: F:bot_signaler.py†L1311-L1336
- W pętli zarządzania pozycjami wykorzystywana jest metoda `log_result`, której `WinrateLogger` nie implementuje.
  > Source: F:bot_signaler.py†L1439-L1488
  > Source: F:helpers.py†L11-L53
- `create_chart` korzysta z `io.BytesIO` oraz kolumny `start`, których brak w przygotowanym DataFrame (zawiera kolumnę `timestamp`).
  > Source: F:bot_signaler.py†L1214-L1256
  > Source: F:utils.py†L37-L47
- `MAX_POSITIONS` użyty przy obsłudze callbacków nie jest zdefiniowany, co spowoduje błąd przy akceptacji sygnału.
  > Source: F:bot_signaler.py†L2038-L2064
- `main` czeka na `asyncio.gather(dp.start_polling, check_signals_loop)` przed uruchomieniem zadania `auto_update_watchlist`, przez co harmonogram aktualizacji nigdy nie startuje.
  > Source: F:bot_signaler.py†L2087-L2096

## Roadmap / TODO
- Zaimplementować realne pozyskiwanie głębokości order book w `get_coin_liquidity`.
  > Source: F:bot_signaler.py†L184-L188

## Załączniki
| Ścieżka | Rola |
| --- | --- |
| `bot_signaler.py` | Główna aplikacja: konfiguracja, strategie, filtry, pętle asynchroniczne i integracja z Telegramem. |
| `wladek_bot/settings.py` | Ładowanie konfiguracji Telegrama z `.env` i środowiska. |
| `wladek_bot/watchlist.py` | Operacje na liście instrumentów i źródłach zewnętrznych. |
| `utils.py` | Pobieranie świec, przeliczenia ATR i klasyfikacja trendu. |
| `risk_filters.py` | Zaawansowane filtry jakości sygnałów i kalkulatory TP/SL oraz wielkości pozycji. |
| `filters.py` | Minimalistyczny filtr EMA/RSI/ATR dla sygnałów. |
| `helpers.py` | Logger skuteczności i proste pomocnicze narzędzia filtrowania/trailing stopu. |
| `diagnostics.py` | Kontrole zdrowia integracji z CoinGecko i Bybit. |
| `trade_manager.py` | Alternatywny menedżer pozycji działający na tych samych narzędziach. |
| `tests/` | Zbiór testów jednostkowych dla kluczowych komponentów. |
> Source: F:bot_signaler.py†L3-L2104
> Source: F:wladek_bot/settings.py†L1-L28
> Source: F:wladek_bot/watchlist.py†L18-L123
> Source: F:utils.py†L15-L219
> Source: F:risk_filters.py†L1-L441
> Source: F:filters.py†L1-L60
> Source: F:helpers.py†L11-L69
> Source: F:diagnostics.py†L24-L87
> Source: F:trade_manager.py†L1-L190
> Source: F:tests/test_utils.py†L1-L115

## Słownik pojęć
- **ATR (Average True Range)** — wskaźnik zmienności używany do kalkulacji adaptacyjnych TP/SL i trailing stopów.
  > Source: F:risk_filters.py†L330-L353
- **Funding rate** — okresowa opłata finansowania kontraktów, filtrowana przy ocenie sygnałów.
  > Source: F:bot_signaler.py†L165-L180
- **Open interest** — miara zaangażowania rynku futures wykorzystywana w filtrach jakości.
  > Source: F:bot_signaler.py†L138-L158

## Luki informacyjne
- Brak implementacji `get_candles`, co uniemożliwia generowanie rzetelnego raportu `/positions`.
  > Source: F:bot_signaler.py†L1311-L1336
- Nie zdefiniowano limitu `MAX_POSITIONS`, więc nie wiadomo, jaki poziom ryzyka był planowany przy akceptacji sygnałów.
  > Source: F:bot_signaler.py†L2038-L2064
- Nie ma dostępnych danych o faktycznej implementacji logowania wyników (`WinrateLogger.log_result`), co utrudnia ocenę pełnego cyklu zarządzania pozycją.
  > Source: F:bot_signaler.py†L1439-L1488
  > Source: F:helpers.py†L11-L53
