
Plain text 
main.py 
# Nemat AI - Version 1

print("Nemat AI started")

bot_name = "Nemat AI"

print("Welcome to", bot_name)

crypto_prices = {
    "bitcoin": 108000,
    "ethereum": 3500,
    "solana": 180
}

print("Market Data:")

for coin in crypto_prices:
    print(coin, "=", crypto_prices[coin], "USD")
