[README_event-financials.md](https://github.com/user-attachments/files/35837292/README_event-financials.md)
# Bingo Bash – Event Financials

Financial models for **Bingo Bash**, a charity music bingo night organised by second-year Business and Management students at the Institute of Art, Design and Technology (IADT), Dublin. The event took place on **10 December 2026** at The Graduate, Dublin, and the funds raised go to **Beaumont Hospital**.

## My role: Finance Officer

I was the **Finance Officer** of the project and led a team of three in the finance group: one member supported the work and one managed the receipts for items bought by the team.

My responsibilities were:

- **Ticket pricing:** setting early-bird, regular and discounted ticket prices.
- **Income tracking:** recording sales by payment method (Revolut, cash, Eventbrite) and comparing them with weekly targets.
- **Weekly reporting:** presenting the ticket sales trend to the team each week.
- **Spreadsheet models:** building the workbook in this repository, specific to this event.

The project plan (PID, WBS, Gantt chart, risk register, RACI and more) is in a separate repository: [event-project-planning](https://github.com/manuelsalvoo/event-project-planning).

## Repository contents

| File | Description |
|---|---|
| `Balance_Sheet_Bingo_Booze.xlsx` | Event balance sheet: expenses, budget, weekly sales tracking and final statistics |
| `Ticket_Sales_Register_anonymised.xlsx` | Register of every ticket sold, with price, sales platform and net income per ticket, one sheet per sales day (buyer names removed for privacy) |

### Balance sheet – sheets

| Sheet | Content |
|---|---|
| **General** | Event overview: expenses (venue deposit, equipment), budget (initial funds from the Student Union), tickets sold, expected turnover and discount rate |
| **Sales Track** | Weekly sales tracking from 2 November: income by payment method (Revolut, cash, Eventbrite) for early-bird, regular and discounted tickets, with a weekly target, the difference in € and % and the weekly profit |
| **Final Balance & Statistics** | Final turnover, total tickets sold, average ticket price, turnover per sales day, expected turnover and final discount rate |

### Ticket sales register – sheets

One sheet per sales day (Monday 02 Nov, Thursday 05 Nov, Monday 16 Nov, plus empty sheets for the following sales days) and a **Final Balance** sheet. Each ticket row records the ticket type (early bird or general admission), the price it was sold at, the platform (Eventbrite, Revolut or cash) and the **profit after tax**: the amount received once platform fees and discounts are taken out. Each sheet ends with the expected total, the real total and the difference in € and %.

### Key figures (from the register)

| Metric | Value |
|---|---|
| Tickets sold | **113** over 3 sales days (31 early-bird at €7, the rest general admission at €10–€12) |
| Gross ticket value | **€1,075.00** |
| Net income after platform fees and discounts | **€914.11** |
| Sales by platform | Revolut 60, Eventbrite 52, cash 1 |
| Equipment expenses | €173.25 |
| Venue deposit | €200.00 |
| Initial funds (Student Union) | €400.00 |

Prices went from an early-bird price of €7 to €10 and then €12 for general admission, and tickets could be bought through Eventbrite, Revolut or in cash.

## How the model works

- Each sales week has a **target** (tickets × price), the **actual income** by payment method and the **difference** in € and %.
- The **General** sheet pulls the totals from the other two sheets, so expenses are the only values to enter by hand.
- The daily sheets in the ticket register feed the weekly totals in the balance sheet through linked cells. The two workbooks are separate files, so the links show as external references when the balance sheet is opened on its own.

## Tools

Microsoft Excel (formulas, cross-sheet and external links).

## Author

Manuel Salvo – Finance Officer, Bingo Bash project team, IADT.
