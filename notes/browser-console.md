# Browser console (fund websites)

Dec 2025 – Jan 2026 · Gemini and ChatGPT

## How it started

I wanted a list of the companies in a fund's portfolio, with a description of each one. On the first website I tried (ARAF, an agriculture fund in Africa), the descriptions only appeared when you clicked a logo, so I couldn't just copy and paste them.

Gemini gave me three options: copy them one at a time, run a bit of code in the browser, or use a scraping tool. It called learning the second one "like finding a skeleton key for the web." After ARAF, I used it for two more funds, AgDevCo and ABC Fund.

## How it works

- Open the website, right-click on the page and choose **Inspect**. That shows the code behind the page. Each part of the page has a label, and the LLM needs the right labels to find what you want.
- Ask the LLM to write code that finds those parts and puts them in a table.
- Click the **Console** tab, paste the code and press Enter.
- If it doesn't work, tell the LLM what happened and try again. Expect some trial and error.

From my notebook, what the code does: **gather** the web addresses, **request** each page, **parse** the description, **display** a table.

**Be careful:** code you paste there can do anything you can do on that website, so only use it on sites where you're not logged in, and never paste code from a stranger. Chrome makes you type "allow pasting" the first time for that reason.
