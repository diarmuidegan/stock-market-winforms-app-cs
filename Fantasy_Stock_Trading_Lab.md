Applications Development (SD2) - 20%
# **Fantasy Stock Trading Application**
## **Objective**
Develop a system that allows users to buy, sell, and track fantasy stocks in a simulated market. The system should support market conditions selection (Bull or Bear Market) and include Black Swan Events, which are rare, unpredictable market-shifting events that significantly affect stock prices.
## **System Requirements**
### **1. User Registration**
\- Users can register an account with a username, email, and a starting balance (€10,000 virtual money).

\- Each user has a unique account ID.
### **2. Stock Market Simulation**
\- The system provides a list of fantasy stocks that users can trade.

\- Each stock has:

`  `- Stock Symbol (e.g., FNTX, DRGN, SHDW)

`  `- Company Name (e.g., "Fantasia Tech", "Dragon Industries")

`  `- Market Sector (e.g., Tech, Energy, Healthcare)

`  `- Current Price (€)
### **3. Portfolio Management**
\- Users can own multiple stocks, and each stock can be owned by multiple users.

\- When a user buys a stock, the system should:

`  `- Deduct the cost from their balance.

`  `- Add the stock to their portfolio.

\- When a user sells a stock, the system should:

`  `- Remove it from their portfolio.

`  `- Credit the sale amount to their balance.
### **4. Market Conditions Selection**
\- Users can select the type of market at the start of their trading session:

`  `- Bull Market → Stock prices are more likely to increase (+1% to +7%).

`  `- Bear Market → Stock prices are more likely to decrease (-1% to -7%).

\- The system simulates stock price changes every few minutes based on the selected market condition.
### **5. Black Swan Events**
\- Occasionally, a Black Swan Event occurs, causing extreme price movements (+50% or -50%).

\- Events occur randomly and impact specific market sectors.

\- Examples of Black Swan Events:

`  `- "Breakthrough AI Tech Released" → Tech stocks rise by 50%.

`  `- "Pandemic Outbreak" → Medical protection companies surge, travel stocks crash.

`  `- "Oil Crisis" → Energy stocks rise by 30%, tech stocks fall by 20%.

`  `- "New Government Regulations" → Random sector loses 40% value.
### **6. Leaderboard & Rankings**
\- The system should rank users based on their total portfolio value (cash + stock holdings).

\- Display the top 5 traders with the highest total net worth.
### **7. Stock Price History Tracking**
\- Every stock price change should be stored with its date and time.

\- A separate component should maintain the price history of stocks over time.
