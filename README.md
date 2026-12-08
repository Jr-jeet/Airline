# Airline

✈️ Airline Customer Loyalty Analysis

Analysis of an airline loyalty program to find high-value customers, flight activity patterns, and cancellation trends, using MySQL and  present in Power BI.

📊 Dataset

File	Description	Rows
Customer_Loyalty_History__clean.csv	Customer profile: city, salary, loyalty card, CLV, enrollment and cancellation dates	16,737
Customer_Flight_Activity__clean.csv	Monthly flights, distance and points per customer (2017-2018)	~391,000

Both tables are linked by Loyalty_Number.

🛠️ Tools

• MySQL: data loading and analysis queries
• Power BI: dashboard 
• python : Pandas,Numpy
❓ Business Questions
• Cancelation on the loyalty card
• total_flight
• Which customer has the highest CLV (investment in the company)?
• Which customer took the most flights?
• How many customers have cancellation records, and what percentage is that?
• Which loyalty card has the most cancellations?
• Which enrollment year has the highest cancellation count?
• How many points have customers accumulated?
• Who are the high-value customers?
• What are the average salary and total flights?
• which month has highest cancelltion
🔍 Key Findings
• and last months has highest canceltion
• Highest CLV: customers 615459 and 652627 tie at 83,325.38 
• Most flights: customer 336882 with 106 flights


🗂️ Project Structure

Airline/
├── data/            # CSV files
├── sql/             # MySQL queries
├── dashboard/       # Power BI (.pbix) file


KPI cards (total flights, average salary,Total_revenue,non_canceltion rate,Avg_clv).

👤 Author
JEET 
