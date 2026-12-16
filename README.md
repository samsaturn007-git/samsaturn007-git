<picture>
  <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/samsaturn007-git/samsaturn007-git/main/assets/orbit/saturn-small.png">
  <img src="assets/orbit/saturn.png" width="100%" alt="Samuel D’souza, full-stack developer working on browser testing, web and mobile apps">
</picture>

I build tools for debugging browser tests. With **TestGrid**, I can trace a failed run back to the worker that picked it up. With **ReproStamp**, I can show a reviewer the exact same test failing before my patch and passing after it.

[Portfolio](https://samuel-portfolio-topaz.vercel.app) · [LinkedIn](https://www.linkedin.com/in/samuel-dsouza) · [All repositories](https://github.com/samsaturn007-git?tab=repositories)

## [TestGrid](https://github.com/samsaturn007-git/TestGrid)

TestGrid runs Playwright suites across Chromium, Firefox and WebKit. I use Spring Boot and RabbitMQ to distribute the work and PostgreSQL to track each attempt. If a worker dies, the dashboard keeps the interrupted attempt alongside its retry. You can see where the first worker stopped and how long recovery took.

<a href="https://github.com/samsaturn007-git/TestGrid/blob/main/docs/evidence/chaos/2026-12-07/scoreboard.md">
  <picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/samsaturn007-git/samsaturn007-git/main/assets/orbit/recovery-small.png">
    <img src="assets/orbit/recovery.png" width="100%" alt="All 100 trials passed on 7 December 2026. Median recovery took 78.4 seconds for a worker killed mid-run, 43.5 for a broker restart and 2.3 for a duplicate message.">
  </picture>
</a>

**[Explore recorded runs](https://samsaturn007-git.github.io/TestGrid/)** · [See all ten recovery drills](https://github.com/samsaturn007-git/TestGrid/blob/main/docs/evidence/chaos/2026-12-07/scoreboard.md) · [Architecture](https://github.com/samsaturn007-git/TestGrid#architecture)

## [ReproStamp](https://github.com/samsaturn007-git/ReproStamp)

In my checkout demo, entering a $10 discount code makes the order **more expensive**. My Python CLI runs the same test before and after a patch, then saves the screenshots, traces and results in a receipt you can replay.

<a href="https://samsaturn007-git.github.io/ReproStamp/">
  <picture>
    <source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/samsaturn007-git/samsaturn007-git/main/assets/orbit/receipt-small.png">
    <img src="assets/orbit/receipt.png" width="100%" alt="SAVE10 on a $100 order. The original and the first patch both charged $110. The fix charged $90.">
  </picture>
</a>

**[Compare the receipts](https://samsaturn007-git.github.io/ReproStamp/)** · [Walk through the bug](https://github.com/samsaturn007-git/ReproStamp/blob/main/docs/demo/README.md) · [Run it locally](https://github.com/samsaturn007-git/ReproStamp#explore-a-receipt-locally)

## Web and mobile work

I built [Arthik360](https://samuel-portfolio-topaz.vercel.app/work/arthik360) during my internship at **Genofin Labs**, connecting identity verification and investment data to a React dashboard. At **TechEntrepreneurs**, I worked on iOS and Android apps in React Native and Flutter.

[Smart X](https://samuel-portfolio-topaz.vercel.app/work/smart-x) and [Smart City Management AI](https://samuel-portfolio-topaz.vercel.app/work/smart-city) show two sides of the same city. Residents can report problems from their phones, and operators can review alerts alongside sensor readings.

## Hackathons

- **First place** · DBIT CodeVerse, Mumbai
- **Grand finalist** · Smart India Hackathon 2025
- **Runner-up** · PVG Pune Hackathon

**Creative Head** · Computer Society of India (CSI)
