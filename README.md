
import requests
from bs4 import BeautifulSoup

# Scrape News Headlines
def get_headlines():
    url = "https://www.bbc.com/news"

    response = requests.get(url)

    soup = BeautifulSoup(response.text, "html.parser")

    print("\n--- Latest News Headlines ---")

    headlines = soup.find_all("h2")

    for i, headline in enumerate(headlines[:10], 1):
        print(i, headline.get_text(strip=True))


# Scrape Inspirational Quotes
def get_quotes():
    url = "https://quotes.toscrape.com/"

    response = requests.get(url)

    soup = BeautifulSoup(response.text, "html.parser")

    print("\n--- Inspirational Quotes ---")

    quotes = soup.find_all("span", class_="text")

    for i, quote in enumerate(quotes[:10], 1):
        print(i, quote.get_text())


# Main Program
print("===== WEB SCRAPER =====")
print("1. Get News Headlines")
print("2. Get Inspirational Quotes")
print("3. Exit")

choice = input("Enter your choice: ")

if choice == "1":
    get_headlines()

elif choice == "2":
    get_quotes()

elif choice == "3":
    print("Thank you!")

else:
    print("Invalid choice!")
