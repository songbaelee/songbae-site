# How these tools work

Plain explanations of some of the tools on my cards, with sources at the bottom. For domain names, hosting, JSON and APIs, see [What's behind a website](https://songbae.com/how.html?w=behind-a-website).

## Three places to run code an LLM wrote

You don't have to install anything for these.

| | Who makes it | Where the code runs | Good for | My card |
|---|---|---|---|---|
| **Console** (part of DevTools, explained below) | Whoever makes your browser | In your browser, on the page you have open | Pulling information off a website | [Inspect](https://songbae.com/learning.html?card=Inspect%20%28the%20code%20behind%20websites%29) |
| **Apps Script** | Google | Google's computers | Adding things to Gmail, Docs and Sheets | [Apps Script](https://songbae.com/learning.html?card=Apps%20Script%20%28Gmail%20to%20PDF%29) |
| **Colab** | Google | Google's computers | Working with data and making charts | [Google Colab](https://songbae.com/learning.html?card=Google%20Colab%20%28career%20video%29) |

They also use different languages: the Console and Apps Script use JavaScript, and Colab mostly uses Python. The LLM takes care of that if you tell it where you're going to run the code.

**Be careful with the Console:** never paste in code from a stranger, and don't use it on a site where you're logged in. The code can do anything you can do there.

## Looking behind a website: DevTools

When you open a website, it sends your computer a set of instructions (code), and your browser turns them into the page you see. DevTools, short for developer tools, lets you see that code and try things with it.

**Who makes it:** whoever makes your browser. Every major browser comes with its own version, so there's nothing to install: Google's is in Chrome, Microsoft's is in Edge, Mozilla's is in Firefox and Apple's is in Safari. In Safari, you have to turn it on first (Settings, Advanced, "Show features for web developers").

**How to open it:** on a computer, right-click on a page and choose Inspect.

**View page source or Inspect?** You'll see both when you right-click.

- **View page source** shows the code as the website sent it. You can only read it.
- **Inspect** opens DevTools and shows the page as it is right now, including anything that changed after it loaded. You can also change things, but only on the copy loaded on your computer. Refresh the page and it goes back to normal.

**Three tabs to know** (these are Chrome's names):

- **Elements:** the code for each part of the page. This is what Inspect opens.
- **Console:** where you can paste in code and run it on the page.
- **Sources:** where you can save a script, called a snippet, and run it again later.

## Where this comes from

- **DevTools:** [Mozilla, What are browser developer tools?](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Tools_and_setup/What_are_browser_developer_tools) and [Google, Chrome DevTools overview](https://developer.chrome.com/docs/devtools/overview)
- **Snippets:** [Google, Run snippets of JavaScript](https://developer.chrome.com/docs/devtools/javascript/snippets)
- **Turning it on in Safari:** [Apple Support](https://support.apple.com/guide/safari/use-the-developer-tools-in-the-develop-menu-sfri20948/mac)
- **View page source and Inspect:** [456 Berea Street, "Inspect element" is not the same as "View source"](https://456bereastreet.com/archive/201009/inspect_element_is_not_the_same_as_view_source)
- **Why to be careful with the Console:** [Google, on self-XSS attacks](https://developer.chrome.com/blog/self-xss)
- **Apps Script:** [Google, Apps Script overview](https://developers.google.com/apps-script/overview)
- **Colab:** [Google, Colab FAQ](https://research.google.com/colaboratory/intl/en-GB/faq.html)
