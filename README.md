# Multisport Bot Edge95 (completo)

Questo bot:
- Legge automaticamente tutti i CSV in `data/tennis`, `data/soccer`, `data/basketball`
- Usa logiche di accuratezza avanzata (edge ≥ 0.05, probabilità minime più alte, filtro campione minimo)
- Invia i pronostici via Telegram su eventi futuri (≥ 1h dall'inizio)
- Gira in background come worker su Render

## Setup
1. Inserisci i CSV reali nelle cartelle `data/tennis`, `data/soccer`, `data/basketball`
2. Carica il progetto su GitHub
3. Su Render crea un **Background Worker**
   - Build: `pip install -r requirements.txt`
   - Start: `python bot.py`
4. Configura variabili ambiente su Render:
   - `ODDS_API_KEY`
   - `TELEGRAM_TOKEN`
   - `TELEGRAM_CHAT_ID`

