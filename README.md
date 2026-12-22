# Master Developer Tools

## What is this project?

This project is a practical introduction to the tools developers use to understand
and improve websites and applications. Writing code is only one part of software
development. Developers also need to inspect a page, find errors, follow network
requests, debug behavior, and understand performance.

The goal is to practise these skills using a website you are allowed to inspect.
You do not need to change the website's code. You will use browser tools to see
how it works and record what you learn.

## Why learn developer tools?

When an application has a problem, developer tools help answer questions such as:

- Why does this part of the page look wrong?
- What caused this JavaScript error?
- Did an API request fail, and what did the server return?
- Which part of the page is slow?
- Is the browser saving data for this site?

Learning to answer these questions helps you troubleshoot issues instead of
guessing at their cause.

## Tools to explore

Open Chrome DevTools from the browser menu, or right-click a page and choose
**Inspect**. The names and layout of panels can vary slightly between browser
versions.

### 1. Elements: inspect the page

The Elements panel shows the page's HTML and the styles applied to it. Select an
element to see its structure and CSS. You can temporarily change a style or
attribute to see how the page responds. These edits are only in your browser;
they do not change the live website.

**Try it:** Select a heading and temporarily change its text color or font size.

### 2. Console: read and run JavaScript

The Console displays JavaScript errors, warnings, and messages from a page. You
can also enter simple JavaScript expressions to inspect values or test an idea.
Only run code you understand, and do not enter commands from an untrusted source.

**Try it:** Look for errors when the page loads, and note the message and when it
appears.

### 3. Sources: pause and investigate code

The Sources panel lets you view loaded files and pause JavaScript with a
breakpoint. When execution pauses, you can step through the code, inspect the
call stack, and watch values change.

**Try it:** If you find a relevant script, set a breakpoint on a line that runs
when you interact with the page. Trigger that interaction and inspect the
variables.

### 4. Network: follow requests

The Network panel lists requests made by the page, including API calls and
downloads. Select a request to inspect its status, headers, payload, response,
and timing. A failed request may have an error status, take too long, or be
blocked by the browser.

**Try it:** Reload the page with the Network panel open. Inspect at least five
requests and record what each one does.

### 5. Performance: find slow work

The Performance panel records a timeline of browser activity. A recording can
help you see when the page is loading, running JavaScript, rendering, and
responding to interactions. Look for long tasks or work that takes noticeably
longer than nearby activity.

**Try it:** Record a short trace while reloading the page or performing one
interaction. Save a screenshot of the timeline and describe one thing you
noticed.

### 6. Memory: look for memory growth

The Memory panel can capture heap snapshots and help investigate how much memory
the page uses. Comparing snapshots or observing memory after repeated actions
can help identify objects that remain in memory unexpectedly. A single snapshot
does not prove there is a memory leak.

**Try it:** Take a snapshot, perform a repeatable action several times, and take
another snapshot. Note any meaningful difference you can explain.

### 7. Application: inspect browser data

The Application panel shows data a site stores in your browser, such as cookies,
Local Storage, Session Storage, IndexedDB, and cached files. These storage types
have different lifetimes and purposes.

**Try it:** Inspect which storage types the page uses. Do not copy or share
private values such as session cookies or access tokens.

### 8. Security: check the connection

The Security panel provides information about the page's connection, including
HTTPS and certificate details. A secure connection protects data in transit, but
it does not by itself prove that a website or its content is trustworthy.

**Try it:** Check whether the page uses HTTPS and note any browser-reported
connection issues.

### 9. Lighthouse: run an audit

Lighthouse checks a page against categories such as performance, accessibility,
SEO, and best practices. Its results are useful clues, not a complete judgment
of a website. Scores can vary depending on the device, network, and page state.

**Try it:** Run an audit and record the categories tested, the results, and one
recommendation you would investigate.

## Other useful developer tools

- **React Developer Tools:** inspect React components and their props and state.
- **Postman:** send and inspect API requests while developing or testing an API.
- **VS Code Debugger:** set breakpoints and inspect code in a supported project.
- **Git tools:** review changes, compare versions, and track project history.

Use these tools only with websites, accounts, and code you are authorized to
inspect. Avoid collecting or publishing personal data, credentials, or private
session information.

## Practical investigation

Choose a public website or a project you own or have permission to test. Work
through this checklist:

1. Inspect an element and temporarily change one style.
2. Check the Console for JavaScript errors or warnings.
3. Use a breakpoint to investigate one relevant behavior, if the page allows it.
4. Inspect at least five Network requests. Record each request's purpose, status,
   and any useful timing or response information.
5. Record a Performance trace during a page load or interaction.
6. Inspect the site's cookies and browser storage without sharing private values.
7. Run a Lighthouse audit and note one useful recommendation.
8. Capture screenshots that support your observations.

Some sites may not expose a suitable breakpoint, use browser storage, or show
errors. If so, record what you checked and what you observed rather than
inventing a result.

## Findings and screenshots

For each observation, write down:

- **What I checked:** the panel, page area, or action.
- **What I expected:** what you thought would happen.
- **What I observed:** the actual result, including any error or status.
- **What I did:** how you investigated it, such as using a breakpoint or checking
  a request's response.
- **What I learned:** what the result means and what you would try next.
- **Screenshot:** an image that supports the observation.

Before sharing screenshots, hide or crop personal information, account details,
cookies, tokens, and other private data.

## What to submit

Prepare notes that answer:

1. Which tools did you explore?
2. What did you learn from each one?
3. What issues or useful observations did you identify?
4. How did you investigate them?
5. What did your Network, Performance, storage, and Lighthouse checks show?
6. Which screenshots support your findings?

Add your notes and safe-to-share screenshots to your project, then push the
changes to GitHub. Do not publish private website data or credentials.

## Key takeaway

A good developer can write code. A strong engineer can also investigate how an
application behaves, find evidence for a problem, and explain what to improve.
DevTools helps you do that step by step: inspect, measure, debug, and learn.