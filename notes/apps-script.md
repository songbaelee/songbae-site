# Apps Script (Gmail to PDF)

Jul 2025 · ChatGPT, then Gemini

## Why I made it

Before this, saving an email took two steps: print it to a PDF, then upload the PDF to Google Drive. I wanted one button that did both. I also wanted to learn a little about how something like this gets made.

## What Google Apps Script is

[Google Apps Script](https://developers.google.com/apps-script/overview) is Google's tool for adding your own features to Gmail, Drive, Docs and Sheets with small programs. You write (or paste) the code in your browser, and it runs on Google's computers, so there's nothing to install. [Here's how it compares to Colab](https://songbae.com/how.html?w=how-tools-work).

## What the LLM does, and what you do

**The LLM writes two things:** the code, and a settings file that tells Google this is a Gmail add-on and what it's allowed to open.

**You do the rest:** say what you want, paste both pieces in, give permission, try it, and tell the LLM what went wrong.

## How to do it

- **Step 1: Ask the LLM.** Say you want a Gmail add-on, made with Google Apps Script, with a button that saves the open email as a PDF to Google Drive. Ask for the code and the settings file (appsscript.json).
- **Step 2: Start a project.** Go to [script.google.com](https://script.google.com) and click New project.
- **Step 3: Paste in the code.** Replace what's already there, so nothing is in there twice.
- **Step 4: Paste in the settings.** The settings file is hidden at first. In Project Settings, check the box to show "appsscript.json" in the editor. Then open that file, replace what's in it, and save.
- **Step 5: Install it.** Click Deploy, then Test deployments, then Install.
- **Step 6: Try it.** Refresh Gmail, open an email and click the add-on's icon on the right. Google will ask for permission, with a warning that names you as the developer, because you are.
- **Step 7: If you get an error,** paste it into the LLM and ask for a fix. Or do what I did, and try another LLM.

## What the code does

- When you open an email, it shows a "Save to Google Drive" button in the side panel.
- When you click the button, it reads that email and uses the subject line as the file name.
- It turns the email into a PDF.
- It looks for a "Gmail PDFs" folder in Google Drive, and makes one if it isn't there.
- It saves the PDF there and shows a message that it worked, or what went wrong.

## How it went for me

I made two versions on the same afternoon, July 1, 2025. ChatGPT's version stopped with this error: "TypeError: redeclaration of const FOLDER_ID." Instead of fixing it, I started a new project and finished with Gemini. About 45 minutes later, it saved its first PDF.

I don't know exactly what I asked, because I couldn't find the chat. [Gemini deletes chats after 18 months](https://support.google.com/gemini/answer/13278892) unless you change the setting, and this one was from 18 months ago. If you want to keep your old chats, change that setting.

## What I tried next

- **Financial reports (February 2026):** I tried to make something that would pull the data out of financial reports and into a Google Sheet. It got too complicated, so I gave up.
- **Calendars (May 2026):** my work and personal calendars weren't syncing properly, and I tried to fix that. It never worked.
- **Contacts (December 2026):** this one works. Every night, it copies my Google contacts into a Sheet, so I can ask about them in a chat. Google lets you query contacts, but only some of the fields, and I mostly wanted to search my notes.

## What's different now

In 2025, I had to copy and paste the code myself. Now [Gemini can write it right in Google's editor](https://workspaceupdates.googleblog.com/2026/11/customize-and-extend-workspace-with-apps-script.html), if you have a paid plan, and you approve each change. And Claude has used Apps Script in the background for me, and I didn't even realize it.
