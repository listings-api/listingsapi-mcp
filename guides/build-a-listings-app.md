# Build a listings app with your AI agent

Use the Listings API MCP server to have an AI coding agent build a custom listings app: one that shows which directories each business is submitted to, the status of every listing, and the business's reviews and posts. This guide covers the build and the checks to run afterwards.

Based on the walkthrough by Aniruddha Basu, Lead Software Engineer at Listings API. He uses Claude in the video; any MCP client that can write and run code works the same way. [Watch the walkthrough and read the full guide](https://www.listingsapi.com/blog/business-listings-api-build-custom-app-mcp?utm_source=github&utm_medium=syndication&utm_campaign=seed_content).

## Before you start

- **A Listings API account.** You need one for the full walkthrough. A Day Pass, when it is offered, lets you try locations and listings in the sandbox, but it excludes reviews, posts, analytics and connected accounts. See [What you need](../README.md#what-you-need).
- **A coding agent connected to the server,** such as Claude Code, Codex, Cursor, Windsurf, Gemini CLI or Cline. See [Setup](../README.md#setup).

## 1. Ask for the app

Ask your agent to build a custom app, then integrate Listings API into it through the MCP server. Try this prompt:

```text
Build a web app for managing business listings, then integrate it with
Listings API through the Listings API MCP server. For each location, show
which directories the business is submitted to, the status of each listing
and the data that comes back, plus the location's reviews and posts.
Design: <describe the look you want>.
```

The app is fully custom, so describe the design and features you want. In the video, a short prompt asking only for listings, reviews and posts was enough; the agent worked out the rest.

## 2. Let the agent wire it up

The agent uses the MCP server to explore the API and connect the app to your account. In the video, it writes a map of the endpoints it found before coding. If your client asks for approval before it uses a tool, review the request and approve it.

The app itself calls the [REST API](https://listingsapi.com/docs). Keep its API key on the server side, never in the browser or in the repository. OAuth tokens apply only to the MCP endpoint.

Then check that the app loads the locations in your account.

## 3. Check directory status

- **Check each location's list of publishers.** In the video, each listing shows a status: live, action required (a connection is needed) or an error.
- **Spot-check a few live sites** against your dashboard. In the video, the published listings match it.

## 4. Connect Google and Facebook

Each connection is separate, and each profile has to be matched to its location. See [Things worth knowing before you start](../README.md#things-worth-knowing-before-you-start).

- **Google:** connect the business's Google account so your data reaches Google. No Google listing yet? The API can create a Google Business Profile.
- **Facebook:** connect an existing account. There is no endpoint that creates a Facebook page.
- **Reviews and posts stay empty until the Google listing is connected,** as with the demo locations in the video. Listings that need no connection are submitted even before Google is connected.

## 5. Run reviews, posts and analytics

- **Reading reviews:** Google and Facebook on every plan, Yelp on Growth and Enterprise.
- **Replying to reviews:** Google, Facebook and Yelp. Replies are public on the review site.
- **Posts:** Google and Facebook, for one location or many at once.
- **Analytics:** Google, Facebook and Bing performance for each location.

## Make it yours

- **White label it.** Customers use your name and brand, with no Listings API login in their way. Google and Facebook connection screens are the exception.
- **Already run an app?** Use the MCP server to integrate Listings API into it, even one built on another provider's API, or call the REST API straight from your back end.
