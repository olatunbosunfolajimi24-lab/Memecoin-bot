import requests, time, asyncio
from telegram import Bot

# --- FILL THESE IN ---
TOKEN = '8794719954:AAEcAz6pCJdOfK5wwJgvQvhw-TZi7ADRBD0'
MY_ID = '6620107353'
# ---------------------

async def main():
    bot = Bot(token=TOKEN)
    seen = set()
    print("Scanning DexScreener...")
    
    while True:
        try:
            # Check latest token profiles
            res = requests.get("https://api.dexscreener.com/token-profiles/latest/v1").json()
            for item in res:
                addr = item.get('tokenAddress')
                p_res = requests.get(f"https://api.dexscreener.com/latest/dex/tokens/{addr}").json()
                pairs = p_res.get('pairs', [])
                
                if pairs:
                    p = pairs[0]
                    mc = p.get('marketCap', 0)
                    pid = p.get('pairAddress')
                    
                    if mc >= 10000 and pid not in seen:
                        msg = f"🚀 10K+ MCAP!\n{p['baseToken']['symbol']}\nMC: ${mc:,.0f}\n{p['url']}"
                        await bot.send_message(chat_id=MY_ID, text=msg)
                        seen.add(pid)
        except:
            pass
        await asyncio.sleep(60)

if __name__ == "__main__":
    asyncio.run(main())
