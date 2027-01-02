# What's behind a website

Plain explanations of what makes a website work and how it gets its information, with sources at the bottom. This goes with [How these tools work](https://songbae.com/how.html?w=how-tools-work), which is about where code runs.

## The pieces

| | What it is | My card |
|---|---|---|
| **Domain name** | The name people type in, like songbae.com. You rent it; you never really own it. In my notes I called it the "label on front door." | [songbae.com](https://songbae.com/learning.html?card=Making%20a%20website%20%28songbae.com%29) |
| **DNS** | The directory that tells browsers which computer a name points to. A **CNAME** is one kind of entry in it, which points one name to another name. | [songbae.com](https://songbae.com/learning.html?card=Making%20a%20website%20%28songbae.com%29) |
| **Hosting** | The computer where the website's files sit | [songbae.com](https://songbae.com/learning.html?card=Making%20a%20website%20%28songbae.com%29) |
| **JSON** | A text file of data, set up so programs can read it | [Publishing data](https://songbae.com/learning.html?card=Publishing%20data%20%28fund%20portfolios%29) |
| **API** | A way for one program to ask another for something | [Claude API](https://songbae.com/learning.html?card=Claude%20API%20%28comparing%20funds%29) |

## Which companies do what

One company can do more than one of these, which is part of what makes it confusing.

| | Rents domain names | DNS | Hosting | What I use it for |
|---|---|---|---|---|
| **GoDaddy** | Yes | Yes | Yes | Nothing |
| **FastWebHost** | Yes | Yes | Yes | Renting the name songbae.com |
| **Cloudflare** | Yes | Yes | Yes | DNS for songbae.com, and hosting my page that compares funds |
| **GitHub Pages** | No | No | Yes | Hosting songbae.com |

## What's the difference between JSON and an API?

- **A JSON file** just sits there. Everyone who opens it gets the same thing, until someone changes the file.
- **An API** answers a request. What you get back depends on what you ask for.

They often go together, because an API's answer can come back as JSON.

Many APIs need a **key,** which is like a password. It shows who is asking, and who pays if it costs money. Don't put a key in a web page, because anyone can look at the page's code and copy it.

## How they work together

**When you open [my funds page](https://songbae.com/funds.html):**

- Your browser uses DNS to find out where songbae.com is.
- GitHub Pages, the host, sends back the page.
- The page gets my JSON file of funds and turns it into the table you see.

**When someone typed a fund into my page that compares funds:**

- The page sent the name of the fund to Claude's API.
- Claude searched the web and sent back an answer as JSON.
- The page added the fund to the chart.

## Where this comes from

- **Domain names:** [Mozilla, What is a domain name?](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_domain_name) and [Cloudflare, What is a domain name registrar?](https://www.cloudflare.com/en-ca/learning/dns/glossary/what-is-a-domain-name-registrar/)
- **DNS:** [GoDaddy, What is DNS?](https://www.godaddy.com/help/what-is-dns-665) and [GitHub, About custom domains](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages)
- **Hosting:** [ICANN, Domain name industry](https://www.icann.org/resources/pages/domain-name-industry-2017-06-20-en) and [GitHub, GitHub Pages](https://docs.github.com/en/pages)
- **Cloudflare:** [renting names](https://developers.cloudflare.com/registrar/) and [hosting](https://blog.cloudflare.com/full-stack-development-on-cloudflare-workers/)
- **JSON:** [Mozilla, Working with JSON](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/JSON)
- **API:** [Mozilla, API](https://developer.mozilla.org/en-US/docs/Glossary/API)
- **FastWebHost, and how my sites are set up:** my own notes and emails
