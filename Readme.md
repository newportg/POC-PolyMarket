# Polymarket 

Polymarket is the world's largest decentralized prediction market. It allows users to trade shares on the outcomes of real-world events—ranging from elections and sports to weather and global conflicts—using the USDC stablecoin on the Polygon blockchain. 

## Core Functionality

* Predictive Markets: Users buy "Yes" or "No" shares for future events. Each share is priced between $0.01 and $1.00.
* Pricing as Probability: The price directly reflects the market's estimated chance of an event happening. For example, a $0.65 share indicates a 65% probability.
* Peer-to-Peer Trading: Unlike traditional sportsbooks, users trade directly with each other through a Central Limit Order Book (CLOB) rather than betting against a "house".
* Blockchain Infrastructure: It uses smart contracts for automated execution and decentralized oracles, specifically the UMA Protocol, to verify event outcomes. 

## Recent Key Developments

* U.S. Relaunch: After being restricted in 2022, Polymarket returned to the U.S. market in December 2025 as a federally regulated exchange overseen by the CFTC.
* Institutional Growth: In October 2025, the Intercontinental Exchange (ICE), owner of the NYSE, invested $2 billion, valuing Polymarket at approximately $9 billion.
* Advisory Board: High-profile figures including polling expert Nate Silver and Donald Trump Jr. have joined as advisors.
* Strategic Partnerships: The platform has secured official prediction market deals with the NHL and UFC. 

## Legality and Controversy

* U.S. Access: While federally legal under the CFTC, the platform still faces legal challenges in individual states like Nevada, Massachusetts, and Tennessee, where regulators argue it constitutes illegal gambling.
* Global Status: It remains blocked or restricted in several countries, including France, the UK, Italy, and Singapore.
* Ethical Concerns: The platform has faced scrutiny for allowing bets on sensitive events such as military strikes and nuclear detonations

# References
* [Polymarket Web Site](http://polymarket.com)
* [Documentation site](https://docs.polymarket.com/)
* [API site](https://docs.polymarket.com/api-reference/introduction)

* [medium](https://medium.com/@gwrx2005/the-polymarket-api-architecture-endpoints-and-use-cases-f1d88fa6c1bf)

Got it — you want an example of how to use the Polymarket Categories API to fetch available market categories.
Polymarket’s API is GraphQL-based, so you can query categories along with their associated markets.
Here’s a complete runnable Python example using requests to query the categories:
Pythonimport requests

# Polymarket GraphQL endpoint
API_URL = "https://gamma-api.polymarket.com/query"

# GraphQL query to fetch categories and some related info
query = """
{
  categories {
    name
    slug
    markets {
      id
      question
      slug
    }
  }
}
"""

def fetch_categories():
    try:
        response = requests.post(API_URL, json={"query": query}, timeout=10)
        response.raise_for_status()  # Raise error for HTTP issues
        data = response.json()

        # Check for GraphQL errors
        if "errors" in data:
            print("GraphQL Errors:", data["errors"])
            return

        categories = data.get("data", {}).get("categories", [])
        if not categories:
            print("No categories found.")
            return

        # Display categories and first few markets
        for cat in categories:
            print(f"Category: {cat['name']} (slug: {cat['slug']})")
            for market in cat.get("markets", [])[:3]:  # Limit to first 3 markets
                print(f"  - {market['question']} (slug: {market['slug']})")
            print()

    except requests.exceptions.RequestException as e:
        print("Network or request error:", e)

if __name__ == "__main__":
    fetch_categories()

How it works:

API Endpoint:
Polymarket’s GraphQL endpoint is https://gamma-api.polymarket.com/query.
GraphQL Query:
The query requests:

categories → name, slug
Related markets → id, question, slug


Error Handling:

Handles HTTP/network errors.
Checks for GraphQL errors in the response.


Output:
Prints each category and up to 3 example markets.


✅ This script is ready to run — just pip install requests if you don’t have it.
If you want, I can also give you a JavaScript/Node.js version for the same API call.
Do you want me to prepare that Node.js example too?
