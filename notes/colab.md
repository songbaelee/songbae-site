# Google Colab (career video)

Dec 2025 – Jan 2026 · Gemini

![Animated Venn diagram of my career: three circles, Validation, Technical and Mission, that grow and shrink from one job to the next](images/career-video.gif)

This version has more generic titles than the one I posted, so it makes sense to people besides me.

## How it started

Over the holidays, we were at the bookstore for my kids. While I waited for them, I flipped through [a book about LinkedIn](https://www.amazon.com/dp/1523514167) by [Omar Garriott](https://www.linkedin.com/in/ogarriott/) and [Jeremy Schifeling](https://www.linkedin.com/in/schifeling/) that talked about finding a job that meets all your criteria. It also said that how much each one matters changes over your career. That made me wonder how mine had changed over the jobs I've had, and how I could show it.

## Why Gemini

I gave the same prompt to three LLMs, asking for a simple Venn diagram, and Gemini came up with the best one. I'm guessing that's why I also went with Colab. This is what ChatGPT drew:

```
        _________        _________
       /         \      /         \
      /     A     \____/     B     \
      \           /    \           /
       \_________/      \_________/
              \            /
               \__________/
                   C
```

## How it works

- **Google Sheet:** one row for each job, with a score from 0 to 10 for each circle.
- **Google Colab:** a free place to run code in your browser, with nothing to install. Gemini wrote the code (in Python). It reads the Sheet and draws the video.
- **To change the video,** you change a number in the Sheet and run the code again.

It's a little like [Apps Script](https://songbae.com/learning.html?card=Apps%20Script%20%28Gmail%20to%20PDF%29): in both, an LLM writes code, you paste it into a Google page, and Google's computers run it. Apps Script is for adding things to Gmail, Docs and Sheets. Colab is more for working with data and making charts.

## If you want to make one

Here are [my instructions](https://docs.google.com/document/d/1SoOaPir_K0lkSeuGz4ZZPUywmsF6SsJCkjVIKtoPdjs/edit?usp=sharing) and [my code](https://colab.research.google.com/drive/1ccmQWEd0P24mE3xJaSCBcPz-usQ4Uy7o?usp=sharing). You don't need to know how to code.
