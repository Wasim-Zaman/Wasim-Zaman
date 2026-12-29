<h1 align="center">Wasim Zaman</h1>

<p align="center">
  <strong>Senior Full Stack Engineer &amp; Team Lead at GS1 Saudi Arabia</strong><br>
  Founder of SairaTec
</p>

<p align="center">
  <a href="https://wasim-zaman-portfolio.vercel.app/"><strong>Portfolio</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/Wasim-Zaman?tab=repositories">Repositories</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/wasim-zaman-8227a6252/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:wasimxaman13@gmail.com">Email</a>
</p>

**I’ve worked on both sides of a barcode scan.** On the phone, I integrated the scanner into the GS1 KSA app as the lead Flutter developer. On the server, I built an API that looks up product data using a Global Trade Item Number (GTIN).

At **GS1 Saudi Arabia**, I lead an engineering team and work on API design, database architecture, and production releases. My main tools are TypeScript with Node.js and Dart with Flutter.

Through **SairaTec**, I build independent mobile apps. One of them, **NanoMind**, runs AI models directly on the device so people can use it offline.

## [GitScribe](https://github.com/Wasim-Zaman/GitScribe) · From Git history to a weekly report

A feature might take five commits to finish. In a weekly report, it probably deserves one row. I built GitScribe to turn that history into a work log you can paste into Google Sheets.

```bash
python main.py --repo ~/code/api \
  "my commits this week"
```

**How do you catch a missing commit in an AI-generated summary?**

I ask the model to group related commits and explain what changed. Each proposed row must include the commit IDs it summarizes.

My Python validator compares those IDs with the ones Git returned. It blocks the export if a commit is missing, appears in two rows, or has an unknown ID. It also takes the dates directly from Git.

[Read the agent instructions](https://github.com/Wasim-Zaman/GitScribe/blob/4c2d171cdc4ffa0ebe9a724414320bbd0137d70a/main.py#L37-L86) &nbsp;·&nbsp; [See the validation code](https://github.com/Wasim-Zaman/GitScribe/blob/4c2d171cdc4ffa0ebe9a724414320bbd0137d70a/tools/output_rail.py#L78-L138)

## Libraries and developer tools

| Project | What you can do with it |
| :--- | :--- |
| [**ZATCA QR Generator**](https://github.com/Wasim-Zaman/zatca-qr-generator) | Generate QR codes for Saudi e-invoices from invoice details or signed data using TypeScript or JavaScript. |
| [**Flutter Easy Paginate**](https://github.com/Wasim-Zaman/flutter_easy_paginate) | Load more items as a user scrolls through a list or grid. Supply your own `onNextPage` callback and loading widget. |
| [**Uploadware**](https://github.com/Wasim-Zaman/uploadware) | Configure file fields, accepted MIME types, and size limits for Express routes using typed Multer middleware. |
| [**Cubit Generator**](https://github.com/Wasim-Zaman/cubit_generator) | Generate a Flutter Cubit and its matching state file with a single Dart CLI command. |

## What I’ve built with teams

**Product data at GS1 Saudi Arabia**<br>
I built the Foreign GTIN API v2 and an AI tool that suggests product classification codes (GPC) and customs codes (HS). For companies managing many products, I added bulk PDF generation for barcodes and QR codes.

**Member and staff portals**<br>
I developed the backend services for both GS1 portals. I also rewrote a legacy service in TypeScript, adding background workers and caching. I set up staging and Jenkins pipelines so the team could deploy without interrupting users.

**Identity and access**<br>
I built a Flutter authenticator that generates time-based one-time passwords. I’m now designing single sign-on with OpenID Connect.

**Real-time patient queues at Nartec**<br>
I worked on a queue management system that issues tickets and tracks patients across departments. The [Node.js API](https://github.com/Wasim-Zaman/qms_api_nartec) publishes queue changes over WebSockets. The [Flutter TV app](https://github.com/Wasim-Zaman/qms_tv_app) displays the queue in the waiting room.

<details>
<summary><strong>My engineering toolkit</strong></summary>

| Area | Tools I use |
| :--- | :--- |
| Backend | TypeScript, Node.js, NestJS, Express, Go, Python |
| Storage | PostgreSQL, SQL Server, MongoDB, SQLite, Prisma |
| Background jobs and messaging | Redis, BullMQ, WebSockets, Socket.IO |
| Mobile | Flutter, Dart, Riverpod, BLoC, Dio, iOS Live Activities |
| Infrastructure | Docker, Jenkins, GitHub Actions, Azure, Linux, Nginx, IIS, PM2 |
| Applied AI | OpenAI Agents SDK, LangGraph, embeddings, retrieval-augmented generation, on-device inference |

</details>

## Work with me

I’m interested in collaborating on Flutter packages, Node.js tooling, and AI applications that work offline. If you use one of my libraries, I’d love to hear about a case it doesn’t handle yet. An example input and the result you expected are a great place to start.

[wasimxaman13@gmail.com](mailto:wasimxaman13@gmail.com) &nbsp;·&nbsp; [Connect on LinkedIn](https://www.linkedin.com/in/wasim-zaman-8227a6252/)
