import os
import re
import sqlite3
import time
from datetime import datetime
import requests
from playwright.sync_api import sync_playwright

TELEGRAM_BOT_TOKEN = os.environ.get("TELEGRAM_BOT_TOKEN")
TELEGRAM_CHAT_ID = os.environ.get("TELEGRAM_CHAT_ID")
DB_FILE = "watch_prices.db"

WATCHLIST = [
    {
        "name": "Seiko 5 Sports Automatic SRPD55K1",
        "platform": "amazon",
        "url": "https://www.amazon.in/dp/B07W49P81R",
        "target_price": 21000,
    },
    # Paste more Amazon / Flipkart / Myntra watch URLs here
]

def init_db():
    conn = sqlite3.connect(DB_FILE)
    conn.execute("""
        CREATE TABLE IF NOT EXISTS price_history (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            watch_name TEXT, platform TEXT, url TEXT,
            price REAL, timestamp TEXT
        )
    """)
    conn.commit()
    conn.close()

def get_all_time_low(url):
    conn = sqlite3.connect(DB_FILE)
    row = conn.execute("SELECT MIN(price) FROM price_history WHERE url = ?", (url,)).fetchone()
    conn.close()
    return row[0] if row and row[0] is not None else None

def save_price(name, platform, url, price):
    conn = sqlite3.connect(DB_FILE)
    conn.execute(
        "INSERT INTO price_history (watch_name, platform, url, price, timestamp) VALUES (?, ?, ?, ?, ?)",
        (name, platform, url, price, datetime.now().isoformat()),
    )
    conn.commit()
    conn.close()

def send_telegram_alert(message):
    if not TELEGRAM_BOT_TOKEN or not TELEGRAM_CHAT_ID:
        return
    requests.post(
        f"https://api.telegram.org/bot{TELEGRAM_BOT_TOKEN}/sendMessage",
        json={"chat_id": TELEGRAM_CHAT_ID, "text": message, "parse_mode": "HTML"},
        timeout=10,
    )

def clean_price(text):
    if not text:
        return None
    cleaned = re.sub(r"[^\d.]", "", text)
    return float(cleaned) if cleaned else None

def scrape_price(page, platform, url):
    try:
        page.goto(url, wait_until="domcontentloaded", timeout=30000)
        page.wait_for_timeout(3000)
        selectors = {
            "amazon": [".a-price-whole", "#priceblock_ourprice", "#priceblock_dealprice"],
            "flipkart": ["div.Nx9bqj.CxhGGd", "div._30jeq3._16Jk6d"],
            "myntra": ["span.pdp-price strong", "span.pdp-price"],
        }.get(platform, [])
        for sel in selectors:
            el = page.locator(sel).first
            if el.count() > 0:
                price = clean_price(el.inner_text())
                if price and price > 500:
                    return price
    except Exception as e:
        print(f"Error scraping {platform}: {e}")
    return None

def main():
    init_db()
    with sync_playwright() as p:
        browser = p.chromium.launch(headless=True)
        context = browser.new_context(
            user_agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36"
        )
        page = context.new_page()

        for watch in WATCHLIST:
            name, platform, url = watch["name"], watch["platform"].lower(), watch["url"]
            target = watch.get("target_price")
            current = scrape_price(page, platform, url)
            if current is None:
                print(f"Could not fetch {name}")
                continue

            prev_atl = get_all_time_low(url)
            save_price(name, platform, url, current)
            print(f"{name}: ₹{current:,.0f} (Prev ATL: {prev_atl})")

            is_new_atl = prev_atl is not None and current < prev_atl
            is_below_target = target is not None and current <= target
            if is_new_atl or is_below_target:
                badge = "🔥 <b>NEW ALL-TIME LOW!</b>" if is_new_atl else "🎯 <b>TARGET HIT!</b>"
                atl_text = f"₹{prev_atl:,.0f}" if prev_atl else "First record"
                send_telegram_alert(
                    f"{badge}\n\n⌚ <b>{name}</b>\n🏪 {platform.title()}\n"
                    f"💰 <b>₹{current:,.0f}</b>\n📉 Prev Low: {atl_text}\n"
                    f"🔗 <a href='{url}'>Buy Now</a>"
                )
            time.sleep(5)
        browser.close()

if __name__ == "__main__":
    main()

