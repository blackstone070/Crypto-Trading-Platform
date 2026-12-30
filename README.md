# Crypto Exchange Simulator

A command-line trading simulator in C++. It replays order data from a CSV file, lets you place bids and asks, matches them at each time step, and tracks your balances in a wallet.

## How it works

| Part | Role |
|---|---|
| `CSVReader` | Parses the order file |
| `OrderBook` | Filters orders and matches asks (lowest first) with bids (highest first), including partial fills |
| `Wallet` | Holds balances and rejects orders you cannot fund |
| `DeveshMain` | Menu and simulation loop |

## Run it

```bash
git clone https://github.com/blackstone070/Crypto-Trading-Platform.git
cd Crypto-Trading-Platform
g++ -std=c++17 main.cpp OrderBook.cpp OrderBookEntry.cpp CSVReader.cpp Wallet.cpp DeveshMain.cpp -o simulator
./simulator
```

The wallet starts with 10 BTC. Enter orders as `product,price,amount`, for example `ETH/BTC,0.023,0.5`, then choose `6` to match them and move to the next time step.

Orders are kept in one sorted vector, which is simple but slow for large files. For a design built around price levels, see [HFT-Order-Book-Engine](https://github.com/blackstone070/HFT-Order-Book-Engine).
