# Binance Futures CLI Trading Bot

### Development Note
I am an 18-year-old from India taking a gap year. I am an aspiring Mechanical/Mechatronics Engineering student aiming for top Canadian universities. For this project, I acted as the systems architect. I designed the ideas, the logic, and the hardware constraints. Because I am still learning advanced software coding, I use AI as my coding tutor and compiler to help me write the actual backend syntax to bring my ideas to life. Honesty is my brand.

### What It Does
This is a command-line trading application for placing orders on the Binance Futures Testnet (USDT-M). It executes market, limit, and stop-market orders. The system handles parameter validation, corrects clock drift automatically, and protects API keys through secure log obfuscation. It also includes a local web dashboard to trigger CLI commands and track execution logs visually.

### How It Works (Architecture)
The system bypasses standard wrapper libraries and interacts directly with the exchange via HTTP REST API calls.

* **Client Layer (`/bot/client.py`):** A custom REST client. It connects to the Binance API, syncs server time to offset latency, and generates cryptographic HMAC-SHA256 hashes to sign order requests.
* **Order & Validation Layer (`/bot/orders.py` & `/bot/validators.py`):** Compiles required payload types. It enforces strict pre-flight business rules on user inputs (price boundaries, quantity, order side dependencies) before allowing network requests.
* **Security & Logging Layer (`/bot/logging_config.py`):** A dual-handler logging system. It uses an obfuscation filter to intercept and mask raw API keys and secrets before printing them to the terminal or writing them to the disk.
* **CLI Engine (`main.py` & `/bot/cli.py`):** The primary shell. It routes terminal arguments to backend order functions and provides an interactive wizard for placing trades.
* **Web UI Dashboard:** A local web interface that controls CLI executions, displays terminal outputs, and traces log histories in real time.

### Tech Stack
* **Core Logic:** Python 3.10+
* **API Integration:** Binance Futures (USDT-M) REST API
* **Web Dashboard:** React, Vite, Express (Node.js)
* **Testing:** Python `unittest`