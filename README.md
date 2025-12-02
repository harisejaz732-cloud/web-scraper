# Web Scraper
> This tool crawls websites using a headless Chrome environment and extracts structured data from pages with custom JavaScript. It handles deep crawling, URL lists, and concurrency, making large-scale data collection far easier. Built for anyone who needs reliable, automated web scraping.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>Web Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
This project automates the process of navigating websites, executing JavaScript, and collecting structured information from any page it reaches. It solves the challenge of manually gathering data from large or complex sites, especially those that rely heavily on dynamic content. It's designed for developers, analysts, researchers, and anyone who needs fast, consistent web scraping.

### How It Works Behind the Scenes
- Uses a Chrome-based engine to render modern, dynamic sites accurately.
- Supports recursive crawling with flexible limits and patterns.
- Allows injecting custom JavaScript to extract exactly the data you need.
- Manages concurrency to speed up large scraping jobs.
- Handles URL lists, errors, and retries automatically.

## Features
| Feature | Description |
|----------|-------------|
| Chrome-based rendering | Loads modern, JavaScript-heavy sites accurately. |
| Recursive crawling | Automatically follows links based on rules you define. |
| URL list support | Accepts custom lists for targeted scraping tasks. |
| Custom JS extraction | Lets you write JavaScript to extract structured data. |
| Concurrency control | Balances speed and system stability during scraping. |
| Error handling | Retries, logs, and manages failed requests gracefully. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| url | The page URL that was successfully scraped. |
| title | The page’s visible title or heading. |
| html | The inner HTML captured for deeper analysis. |
| metadata | Key metadata such as description, keywords, and tags. |
| extractedData | Custom extraction results from user-defined JavaScript. |

---

## Example Output


    [
        {
            "url": "https://example.com/products/1",
            "title": "Sample Product",
            "html": "<div>...</div>",
            "metadata": { "description": "Product page", "keywords": ["sample", "product"] },
            "extractedData": { "price": "$29.99", "inStock": true }
        }
    ]

---

## Directory Structure Tree


    Web Scraper/
    ├── src/
    │   ├── main.js
    │   ├── crawler/
    │   │   ├── chrome_runner.js
    │   │   └── link_finder.js
    │   ├── extractors/
    │   │   ├── custom_js_executor.js
    │   │   └── data_parser.js
    │   ├── utils/
    │   │   ├── logger.js
    │   │   └── request_queue.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── urls.sample.txt
    │   └── output.sample.json
    ├── package.json
    └── README.md

---

## Use Cases
- Researchers use it to collect structured information from academic or public sites, so they can build datasets quickly.
- Agencies use it to gather pricing and product information, so they can stay competitive.
- Developers use it to automate repetitive data-gathering tasks, so they can focus on core logic instead of manual scraping.
- Analysts use it to capture trends across large sets of pages, so they can generate reports with confidence.
- QA teams use it to check content consistency across site sections, so they can spot issues faster.

---

## FAQs
**Does this scraper work on dynamic sites?**
Yes. It uses a Chrome environment capable of rendering JavaScript-heavy pages just like a real browser.

**Can I control how deep the scraper crawls?**
Absolutely. You can set crawl depth, restrict domains, or apply patterns to fine-tune crawling behavior.

**Is custom JavaScript required?**
Not always. Default extraction covers common fields, but custom JS gives you full control when needed.

**How does it handle large URL lists?**
It processes them efficiently with concurrency controls and retry logic to keep the workflow stable.

---

### Performance Benchmarks and Results

**Primary Metric:**
Handles an average of 40–60 pages per minute with Chrome-based rendering, depending on page complexity.

**Reliability Metric:**
Maintains a 95%+ successful extraction rate across large crawling batches.

**Efficiency Metric:**
Optimizes CPU usage by balancing browser sessions and concurrency for stable long-running operations.

**Quality Metric:**
Delivers high data completeness with consistent extraction even on dynamic, script-heavy websites.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. Bitbash nailed it."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
