<!--
  GitHub profile README for Brammash (https://github.com/Brammash23).

  Publish this file as README.md in the public repository Brammash23/Brammash23,
  on the default branch (main). GitHub shows that file on the profile page.
  This workspace is only the draft. Committing here does not update the profile.

  The three Connect badges are placeholders. They are not links.
  When you have real URLs, replace that block with the commented anchors below it.
-->

<h1 align="center">Brammash</h1>

<p align="center">
  <strong>Backend Software Developer</strong><br />
  PHP · Laravel · C# · .NET · PostgreSQL
</p>

<p align="center">
  <img alt="PHP" src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" />
  <img alt="Laravel" src="https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white" />
  <img alt="C#" src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white" />
  <img alt=".NET" src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
</p>

I work on backend systems where the hard problems are query cost, transactions, concurrency, and keeping business data in sync. My production experience is in PHP and Laravel. I currently work in C# and .NET on desktop and local-network applications.

## About me

That production work has been on an enterprise business application covering accounting and financial operations, inventory and stock management, CRM, HRM, business workflows, and the REST APIs in front of them.

The stack for that work is PHP and Laravel, PostgreSQL and MySQL, Eloquent and the query builder, Redis for caching and background processing, and AWS S3 when a sync or import needs a durable transfer. I focus on backend logic, SQL, data processing, and application architecture.

## Current work

Laravel is where my production depth is. C# and .NET are what I am building with now: desktop applications and software that runs on a local network. The two lists below separate what that work uses from what I am actively strengthening. ASP.NET Core is in the second list.

### In use on current .NET work

- C# and .NET desktop application development
- .NET MAUI and XAML, at exposure level
- SQLite
- Local APIs and LAN-based application architecture
- Product and inventory synchronization
- Device-level data mapping
- Database transactions, concurrency handling, and offline-first workflows

### Actively strengthening

- C# fundamentals and OOP, including generics, delegates, and events
- LINQ
- Async/await and tasks
- ASP.NET Core and Minimal APIs
- Entity Framework Core
- PostgreSQL integration from .NET

## Technical skills

The icons are the toolbox. Depth differs across the grid. Current work is the guide.

### Programming languages

![PHP and C#](https://skillicons.dev/icons?i=php,cs&perline=8)

### Backend frameworks

![Laravel and .NET](https://skillicons.dev/icons?i=laravel,dotnet&perline=8)

Laravel is the framework from my production work. .NET is the platform I am working in now.

### Databases

![PostgreSQL, MySQL, and SQLite](https://skillicons.dev/icons?i=postgres,mysql,sqlite&perline=8)

### ORM and data access

![Eloquent ORM](https://img.shields.io/badge/Eloquent_ORM-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Query Builder](https://img.shields.io/badge/Query_Builder-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Entity Framework Core](https://img.shields.io/badge/Entity_Framework_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![LINQ](https://img.shields.io/badge/LINQ-512BD4?style=flat-square&logo=csharp&logoColor=white)

Eloquent and the query builder belong to the Laravel production work. Entity Framework Core and LINQ belong to the .NET work I am strengthening.

### Infrastructure

![Docker, Redis, Nginx, and AWS](https://skillicons.dev/icons?i=docker,redis,nginx,aws&perline=8)

AWS use includes S3 for bulk transfer and import.

### Development tools

![Git, GitHub, and Postman](https://skillicons.dev/icons?i=git,github,postman&perline=8)

![pgAdmin](https://img.shields.io/badge/pgAdmin-336791?style=flat-square&logo=postgresql&logoColor=white)

## Engineering highlights

From production backend work.

### API performance

A party API processing about 1,000 records was taking around 40 seconds. I brought it under 1 second by removing N+1 queries and moving the processing into SQL.

### CRM and data synchronization

Synchronization covered about 10 client companies and 150 users. The performance work was batching, caching, and query restructuring.

The sync itself is module-based: change logging, progress tracked per device, and acknowledgement so a device can confirm what it has already applied.

### Database concurrency

Inventory updates run in database transactions with row-level locking. Product-level locks keep concurrent stock quantities consistent.

### Bulk data processing

Synchronization workflows on about 1.2 million records (12 lakh). Transfer and import used CSV, gzip, and AWS S3.

## Featured projects

Personal projects. These are separate from the production highlights above.

### PostgreSQL Query Analyzer

A Laravel library for PostgreSQL execution plans. It parses `EXPLAIN ANALYZE` output and applies rules to plan nodes, including scans, joins, sorts, and aggregates, so the expensive step is easier to act on.

The public package requires PHP 8.3 or newer and Illuminate's database, console, and support components.

[Brammash23/postgresql-query-analyzer](https://github.com/Brammash23/postgresql-query-analyzer)

![PHP](https://img.shields.io/badge/PHP_8.3-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

### LAN-based inventory management system

A desktop and local-network inventory application. This project is not in a public repository.

A central hub exposes local APIs. Each device keeps SQLite, maps products at the device level, and synchronizes with the hub. The difficult part is concurrent inventory claims: two devices must not commit the same stock. Claims go through transactions and locking, on an offline-first sync flow.

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

## GitHub statistics

These images are rendered by external services from the public GitHub profile for `Brammash23`. The numbers are not written into this file. Counts are from public contributions. The first load can be slow, and a shared public instance can fail when GitHub rate-limits it. Reload later.

<p align="center">
  <a href="https://github.com/Brammash23">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=Brammash23&amp;show_icons=true&amp;hide_border=true&amp;hide_rank=true&amp;include_all_commits=true&amp;theme=github_dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://github-stats-extended.vercel.app/api?username=Brammash23&amp;show_icons=true&amp;hide_border=true&amp;hide_rank=true&amp;include_all_commits=true&amp;theme=default" />
      <img alt="GitHub contribution statistics for Brammash23" height="195" src="https://github-stats-extended.vercel.app/api?username=Brammash23&amp;show_icons=true&amp;hide_border=true&amp;hide_rank=true&amp;include_all_commits=true&amp;theme=default" />
    </picture>
  </a>
  <a href="https://github.com/Brammash23">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=Brammash23&amp;layout=compact&amp;hide_border=true&amp;langs_count=8&amp;theme=github_dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=Brammash23&amp;layout=compact&amp;hide_border=true&amp;langs_count=8&amp;theme=default" />
      <img alt="Most used languages on public repositories for Brammash23" height="195" src="https://github-stats-extended.vercel.app/api/top-langs/?username=Brammash23&amp;layout=compact&amp;hide_border=true&amp;langs_count=8&amp;theme=default" />
    </picture>
  </a>
</p>

Language share is bytes in public repositories. It is not a measure of professional time. C# work that is not in a public repository does not appear there.

<p align="center">
  <a href="https://github.com/Brammash23">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=Brammash23&amp;hide_border=true&amp;theme=github-dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=Brammash23&amp;hide_border=true&amp;theme=default" />
      <img alt="GitHub contribution streak for Brammash23" height="195" src="https://streak-stats.demolab.com/?user=Brammash23&amp;hide_border=true&amp;theme=default" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/Brammash23">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=Brammash23&amp;theme=react-dark&amp;area=true&amp;hide_border=true&amp;radius=8&amp;custom_title=Contribution%20activity" />
      <source media="(prefers-color-scheme: light)" srcset="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=Brammash23&amp;theme=github&amp;area=true&amp;hide_border=true&amp;radius=8&amp;custom_title=Contribution%20activity" />
      <img alt="Contribution activity for the last month for Brammash23" src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=Brammash23&amp;theme=github&amp;area=true&amp;hide_border=true&amp;radius=8&amp;custom_title=Contribution%20activity" />
    </picture>
  </a>
</p>

## Connect

<p align="center">
  <img alt="LinkedIn placeholder. Add your profile URL before publishing." src="https://img.shields.io/badge/LinkedIn-add%20your%20URL-0A66C2?style=flat-square&logo=linkedin&logoColor=white" />
  <img alt="Email placeholder. Add your address before publishing." src="https://img.shields.io/badge/Email-add%20your%20address-444444?style=flat-square" />
  <img alt="Portfolio placeholder. Add your site before publishing." src="https://img.shields.io/badge/Portfolio-add%20your%20site-2F81F7?style=flat-square&logo=googlechrome&logoColor=white" />
</p>

<!--
  Replace the placeholder badges above with this block once the URLs are real.

  <p align="center">
    <a href="https://www.linkedin.com/in/YOUR_HANDLE"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
    <a href="mailto:YOUR_EMAIL"><img alt="Email" src="https://img.shields.io/badge/Email-444444?style=flat-square" /></a>
    <a href="https://YOUR_DOMAIN"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-2F81F7?style=flat-square&logo=googlechrome&logoColor=white" /></a>
  </p>
-->
