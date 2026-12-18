# How to build a full website with an AI assistant from your phone

Building a website from a phone is possible now, and it does not require buying a laptop or spending a year learning to code. It requires two things: knowing what the site says, and testing what came out.

The steps below are how real sites get built. None of them depend on a specific tool.

## What you actually need

1. A phone with a browser.
2. A GitHub account. Free, and the code lives there.
3. Free hosting for static sites, such as GitHub Pages or Cloudflare Pages.
4. Finished text. This is the part people skip, and it is the part that decides whether the site is any good.
5. Time to test. This will not take ten minutes.

## Step 1: write the website before you write any code

Most people start with "make me a website", and that is how you get something that looks fine and says nothing.

Before any code, write down:

- Who the site is for. A customer, a client, a reader.
- Which pages exist. One page per job: home, about, services or products, contact, questions.
- What each page actually says. Write the sentences, not headings.
- What you want a visitor to do. Call, send a message, read an article, download an app.

If you cannot write the content, the AI will fill the gaps with generalities, and generalities are what make a site feel empty.

## Step 2: the first request

Write a request with five parts: the goal, the audience, the pages, the tone, and what to avoid.

For example:

> Write a website for a woodworking workshop in Mansoura. Audience: local families looking for furniture at reasonable prices. Pages: home, our work, about the workshop, contact. Tone: plain and direct. The home page needs a clear headline, three sentences about the work, and suggested images with a description for each. Use HTML and CSS in two files only, and set the page direction for Arabic, right to left. Do not write any prices, and do not invent numbers or testimonials.

Ask for one or two files at first. Large projects from the first prompt come back full of errors you cannot fix from a phone.

## Step 3: put the code on GitHub

1. Create a new repository named after the site.
2. Upload the files. From a phone you can do this in the browser: Add file, then Create new file, then paste the code.
3. Name the main file index.html. Every host looks for it first.

Put a two-line comment at the top of each file with the file name and its job. You will thank yourself when you return to the project a month later.

## Step 4: publish it

On GitHub Pages: open Settings, then Pages, choose the main branch and the root folder. It gives you a live link.

On Cloudflare Pages: connect your GitHub account, pick the repository, and let it build. If the site is plain HTML with no build step, leave the build command empty.

This takes minutes, and the link works on the internet immediately.

## Step 5: test it with your own eyes, on your phone

This is the step people skip, and it is the most important one.

- Open the site on a phone, not a large screen.
- Tap every link. Any link that lands on an error page gets fixed or removed.
- Try submitting any form. If the form does not send, it does not exist.
- Check that images load and text is readable without zooming.
- Check how it opens on a slow connection, because that is what most visitors have.

## Step 6: the basics that let search engines understand you

- A page title with the site name and what it does.
- A two-line description for each page.
- One page per topic. A page that tries to cover everything ranks for nothing.
- A sitemap.xml listing real URLs that return 200. A link that returns an error or a redirect works against you.
- A robots.txt that allows crawlers, with a line pointing to the sitemap.
- Structured data (Organization, LocalBusiness) if the site represents a company.

## Step 7: change things without breaking them

- Keep a copy of a file before editing it. GitHub keeps history, but your own copy is faster.
- Change one thing at a time, then look at the result.
- When you ask for an edit, ask for the complete file back, not the changed fragment. Partial patches are behind most broken sites.
- One commit per change with a clear message, so you can go back.

## Common mistakes

- **Starting with looks.** Visual polish takes an hour at the end. Content takes the time.
- **Putting keys or passwords in the code.** Anything in a site file is readable by any visitor.
- **Publishing before reading.** Read every sentence out loud. A sentence that trips you up will trip up a visitor.
- **Leaving dead links.** Every link in a menu gets opened and checked.
- **Asking to "make it look better" with no examples.** Say exactly what is wrong: spacing, font size, the order of sections.

## How Wudd handles these steps

Wudd works the same way. You describe the website you want, and the system builds it in code on the GitHub account you connect, with no templates, showing you the steps and the result as it goes. It also builds Android apps in code and produces video with an Egyptian voice.

The difference is that the steps above happen inside the conversation, on your phone, without moving code from one place to another.

## The short version

A website does not stand on the code. It stands on clear content, real testing, and links that work. An AI assistant saves you the writing and the building. Your eyes on the result are what separates a website from a page.
