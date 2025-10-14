# currency-exchange
A simple Python program that fetches real-time currency exchange rates using the free ExchangeRate.host API. It lets users convert any amount between two currencies instantly without manually entering rates. The program runs in the terminal and supports all major global currencies.
import requests
import time


def get_exchange_rate(base_currency, target_currency):
    """Fetch live exchange rate between two currencies."""
    url = f"https://api.exchangerate.host/latest?base={base_currency}&symbols={target_currency}"
    response = requests.get(url)
    
    if response.status_code != 200:
        print("Error: Unable to fetch data. Check your internet connection.")
        return None
    
    data = response.json()
    rate = data["rates"].get(target_currency)
    
    if rate is None:
        print("Error: Invalid currency code.")
        return None
    
    return rate


def convert_currency(amount, base_currency, target_currency):
    """Convert amount from base_currency to target_currency."""
    rate = get_exchange_rate(base_currency, target_currency)
    if rate is None:
        return None
    
    converted_amount = amount * rate
    return converted_amount, rate


def main():
    print("=== Live Currency Exchange System ===\n")
    print("Example currency codes: USD, INR, EUR, GBP, JPY, CAD")
    print("Type 'exit' anytime to quit.\n")

    while True:
        base = input("Enter base currency: ").upper()
        if base == "EXIT":
            break

        target = input("Enter target currency: ").upper()
        if target == "EXIT":
            break

        try:
            amount = float(input(f"Enter amount in {base}: "))
        except ValueError:
            print("Invalid amount. Please enter a number.\n")
            continue

        result = convert_currency(amount, base, target)
        if result:
            converted, rate = result
            print(f"\n1 {base} = {rate:.4f} {target}")
            print(f"{amount:.2f} {base} = {converted:.2f} {target}\n")
            print(f"Data fetched at: {time.strftime('%Y-%m-%d %H:%M:%S')}\n")
        else:
            print("Conversion failed. Try again.\n")


if __name__ == "__main__":
    main()
