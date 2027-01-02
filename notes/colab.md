# Python in Colab (career video)

Dec 2025 – Jan 2026 · Gemini

## How it started

Over the holidays, we were at the bookstore for my kids. While I waited for them, I flipped through [a book about LinkedIn](https://www.amazon.com/dp/1523514167) by [Omar Garriott](https://www.linkedin.com/in/ogarriott/) and Jeremy Schifeling that talked about finding a job that meets all your criteria. It also said that how much each one matters changes over your career.

That made me wonder how mine had changed over the jobs I've had, and how I could show it. I ended up with a 30-second video of my 30-year career: three circles, for validation, technical and mission, that grow and shrink from one job to the next. [Here's the LinkedIn post](https://lnkd.in/p/ewiyPiTK).

## How it works

- **Google Sheet:** one row for each job, with a score from 0 to 10 for each circle.
- **Google Colab:** a free place to run Python code in your browser, with nothing to install. The code reads the Sheet and draws the video.
- **To change the video,** you change a number in the Sheet and run the code again.

If you want to make one for your own career, [here's my code](https://colab.research.google.com/drive/1ccmQWEd0P24mE3xJaSCBcPz-usQ4Uy7o?usp=sharing). Save your own copy first, then replace the link to the Sheet with yours.

I also asked three LLMs to draw a simple Venn diagram. ChatGPT made its circles out of slashes and underscores:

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
