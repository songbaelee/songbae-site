# Scraping PDFs (Farm Credit reports)

Jan – Feb 2026 · Gemini, ChatGPT and Claude

## How it went

Karen was entering loan data from Farm Credit's annual reports into a spreadsheet by hand. There are more than 50 lenders in the system, and each one has its own report. I told her, "I have never scraped a 10K but sounds like an interesting exercise."

- **January 20:** I looked through the 2024 report for one lender, Farm Credit East, myself. I found the total loans and the past-due loans, but I couldn't find the restructured loans or the write-offs.
- **The first try:** I gave the report to three LLMs with a list of the numbers I wanted.
- **January 31:** I told Gemini which tables to look for, and had it list every column and show its math. This time, all of its numbers matched Karen's.
- **February 1:** I had the numbers for 2023 too, and a longer prompt that could be used for other reports. I didn't get to the other lenders.

## What they got wrong on the first try

| | Karen's number | What the LLMs said |
|---|---|---|
| **Total loans** | $12.9 billion | All three got it right |
| **90 days past due** | $27.9 million | All three said $0 |
| **Restructured loans** | $19.1 million | All three said $3.0 million, from a table for 2022 |
| **Write-offs** | $4.5 million | Gemini and Claude said $5.6 million, without subtracting what was recovered. ChatGPT got the total but not the breakdown. |

## Looking back

It was a really interesting exercise, but I ran into basically the same issue as I did with [websites](https://songbae.com/learning.html?card=Publishing%20data%20%28fund%20portfolios%29). It seems like the kind of thing that's just better to hire a professional to do at this point. I actually recommended hiring [Vula](https://vula.vc/), and talked to both Karen and Vula about it, but it never went anywhere.

I remember being blown away the first time I used an LLM to read a PDF. Like jumping up from my desk and running to tell my wife. Seems so quaint now.

## Appendix: the prompt that worked

This is what I gave Gemini, with the lists put on one line to save space.

> Please  extract the following information from the attached report.

> Loans Outstanding: Real Estate Mortgage; Production & Intermediate; Agribusiness; Rural Infrastructure; Rural Residential RE; Other; Total Loans $0

> Total 90 days past due

> Loans Modified as Troubled Debt Restructuring: Real Estate Mortgage; Production & Intermediate; Agribusiness; Rural Residential RE; Total Restructurings $0

> Write-offs: Real Estate Mortgage; Production & Intermediate; Agribusiness; Rural Infrastructure; Rural Residential RE; Other; Total Write-offs $0

> For Total 90 days past due, you need to look at the notes and find something  titled like LOANS AND ALLOWANCE FOR CREDIT LOSSES NOTE. In that note, you want to find a table that's labeled something like Loan Delinquencies.

> We want the number on the Total Loans row at the bottom for the column labled Something like 90 Days or More Past Due.

> For Loans Modified as Troubled Debt Restructuring, you need to look at the same note and find a table that's labeled something like Loan Modifications to Borrowers Experiencing Financial Difficulties.

> In that table there will be rows labeled like: Real Estate Mortgage; Production & Intermediate; Agribusiness; Rural Residential RE

> We need totals for each of those rows. for example, the correct total for Real Estate Mortgage would be the sum of these columns: Interest Rate Reduction; Term Extension; Payment Extension; Combination – Interest Rate Reduction & Term Extension; Combination – Interest Rate Reduction   & Payment Extension; Combination – Term Extension & Payment Extension

> Before calculating the totals for Loan Modifications:

> 1. Identify and list the exact title of the table and the page number.

> 2. List every column header found in that table from left to right.

> 3. For each requested loan category row, state the numerical value found under every single column header listed in step 2 (use $0 if the cell is blank or empty).

> 4. Show the math for the final sum by listing each of those values before providing the total.

> We need to do something similar for Write-offs.  Likely in the same note, you will find a table labeled something like Allowance for Credit Losses.

> In this case, you want to find the row labeled something like Charge-offs with the following columns: Real Estate Mortgage; Production & Intermediate; Agribusiness; Rural Infrastructure; Rural Residential RE

> The write-off number will likely be negative.  In that case, we want to take the absolute value. then we want to net the recovery's line against it  In other words, Write-offs are charge-offs net of recoveries.
