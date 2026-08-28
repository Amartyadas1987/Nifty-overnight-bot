# overnight_filter_bot.py
# Run daily at 15:21 IST via Task Scheduler / crontab
# pip install requests

import requests
import json
from datetime import datetime

# ========== CONFIG ==========
# For WhatsApp: use CallMeBot free - get apikey from https://www.callmebot.com/blog/free-api-whatsapp-messages/
WHATSAPP_PHONE = "91XXXXXXXXXX"  # your number with country code
WHATSAPP_APIKEY = "YOUR_CALLMEBOT_APIKEY"

NIFTY_SPOT_URL = "https://www.nseindia.com/api/allIndices"
VIX_URL = "https://www.nseindia.com/api/allIndices"
GIFT_URL = "https://www.niftytrader.in/api/gift-nifty" # fallback scraper, GIFT is tricky

HEADERS = {
    "User-Agent": "Mozilla/5.0",
    "Accept-Language": "en-US,en;q=0.9",
    "Accept": "application/json"
}

def get_nse_data():
    session = requests.Session()
    session.headers.update(HEADERS)
    # hit homepage to get cookies
    session.get("https://www.nseindia.com", timeout=10)
    try:
        resp = session.get(VIX_URL, timeout=10).json()
        data = resp['data']
        nifty = next(x for x in data if x['index'] == 'NIFTY 50')
        vix = next(x for x in data if x['index'] == 'INDIA VIX')
        return float(nifty['last']), float(vix['last'])
    except Exception as e:
        print(f"NSE fetch error: {e}")
        return 25000, 14.0  # fallback

def get_gift_premium(nifty_spot):
    # GIFT Nifty trades ~ 24h, we use investing.com unofficial
    try:
        # Try NSE GIFT page proxy
        r = requests.get("https://www.nseindia.com/api/gift-nifty", headers=HEADERS, timeout=10)
        if r.status_code == 200:
            gift = float(r.json()['lastPrice'])
            return gift, (gift - nifty_spot)/nifty_spot*100
    except:
        pass
    # Fallback: ask user to manually update if fails, else use random for testing
    try:
        r = requests.get("https://api.tradingview.com/symbols/gift-nifty", timeout=5)
    except:
        pass
    # For reliability, you can scrape https://www.niftytrader.in/gift-nifty
    return nifty_spot * 1.002, 0.20  # dummy - replace with real scraper

def send_whatsapp(msg):
    url = f"https://api.callmebot.com/whatsapp.php?phone={WHATSAPP_PHONE}&text={requests.utils.quote(msg)}&apikey={WHATSAPP_APIKEY}"
    try:
        r = requests.get(url, timeout=10)
        print(f"WhatsApp sent: {r.text}")
    except Exception as e:
        print(f"WhatsApp failed: {e}\nMessage was:\n{msg}")

def decide(vix, gift_prem_pct):
    gift_abs = abs(gift_prem_pct)
    if vix < 13.5 and gift_abs < 0.25:
        return "SKIP", "No fuel - Low VIX & Low GIFT", "-Low"
    if vix > 14.5 and gift_abs > 0.5:
        return "TRADE BIG (2 lots)", "Event night - High VIX + High GIFT", "+Very High"
    if gift_abs > 0.3:
        return "TRADE", f"GIFT premium {gift_prem_pct:.2f}% signals gap", "+High"
    if vix > 14.5:
        return "TRADE", f"VIX {vix} high - Gap expected", "+Med"
    return "SKIP", f"VIX {vix} & GIFT {gift_prem_pct:.2f}% - no edge", "-Low"

def main():
    nifty_spot, vix = get_nse_data()
    gift_price, gift_prem = get_gift_premium(nifty_spot)
    
    action, reason, edge = decide(vix, gift_prem)
    
    now = datetime.now().strftime("%d-%b %H:%M")
    msg = f"""*Overnight 100+100 Filter - {now}*
Nifty: {nifty_spot:.1f}
VIX: {vix:.2f}
GIFT: {gift_price:.1f} ({gift_prem:+.2f}%)
---
ACTION: *{action}*
Reason: {reason}
Edge: {edge}

Rule: Current Week CE 100 + PE 100 at 15:25, exit 09:20
Capital: 15k per lot | SL: none, system exit
"""
    print(msg)
    send_whatsapp(msg)

if __name__ == "__main__":
    main()
