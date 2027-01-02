# Inspect (the code behind websites)

Dec 2025 – Jan 2026 · Gemini and ChatGPT

## What all that code is

When you open a website, it sends your computer a set of instructions, and your browser turns them into the page you see. Inspect lets you look at those instructions and even change them. ([More on how it works](https://songbae.com/how.html?w=how-tools-work), including how it's different from View page source.)

## Try it

- Right-click on a headline on any website and choose **Inspect**.
- Double-click the headline's words in the code, type something else and press Enter. The headline on the page changes.
- Refresh the page, and it goes back to normal.

You only changed the copy loaded on your computer. The real website is the same for everyone else.

## What I used it for

I wanted a list of the companies in different investment funds, with a description of each. On the first website I tried, the descriptions only appeared when you clicked a logo, so I couldn't just copy and paste them.

Inspect also has a tab called **Console**, where you can paste in code and run it on the page. I had an LLM write code that went through the page, collected the descriptions and put them in a table. Gemini called learning this "like finding a skeleton key for the web."

I saved six of these scripts in my browser, two for each of three funds: one for the company information and one for the logos. I was hoping to use the same script on similar websites, but they were all too different.

**Be careful with the Console:** never paste in code from a stranger, and don't use it on a site where you're logged in. The code can do anything you can do there.
