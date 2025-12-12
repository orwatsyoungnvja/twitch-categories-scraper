# Twitch Categories Scraper
> Twitch Categories Scraper collects structured insights from Twitch game categories, helping teams understand trends, tags, and live audience interest. It turns keyword-based discovery into actionable data for analysis, planning, and growth across the Twitch ecosystem.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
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
  If you are looking for <strong>twitch-categories-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed Twitch game category information based on custom keywords, transforming raw listings into structured datasets.
It solves the challenge of tracking category popularity and viewer interest at scale.
It’s built for analysts, developers, content strategists, and researchers working with Twitch data.

### Game Category Intelligence
- Discovers Twitch game categories using keyword-driven searches
- Captures live viewer counts to measure real-time popularity
- Collects tags and identifiers for accurate categorization
- Supports multi-keyword runs for broader market coverage

## Features
| Feature | Description |
|----------|-------------|
| Keyword-Based Search | Find Twitch game categories using one or more custom keywords. |
| Comprehensive Game Metadata | Extract IDs, names, slugs, box art URLs, and display names. |
| Viewer Count Tracking | Capture current viewer counts for popularity analysis. |
| Tag Extraction | Collect detailed category tags with localized names. |
| Multi-Keyword Support | Run multiple keyword searches in a single execution. |
| Scalable Crawling | Efficient pagination and scrolling for consistent results. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique identifier of the Twitch game category. |
| name | Official name of the game category. |
| slug | URL-friendly identifier used by Twitch. |
| displayName | Human-readable display name of the game. |
| boxArtURL | Direct URL to the game’s box art image. |
| templateBoxArtURL | Template image URL with dynamic dimensions. |
| tags | Array of category tags with IDs and localized names. |
| viewersCount | Current number of viewers watching the game. |
| keyword | Search keyword that matched the game category. |

---
## Example Output

    [
      {
        "id": "66366",
        "slug": "war-thunder",
        "name": "War Thunder",
        "displayName": "War Thunder",
        "boxArtURL": "https://static-cdn.jtvnw.net/ttv-boxart/66366_IGDB-90x120.jpg",
        "templateBoxArtURL": "https://static-cdn.jtvnw.net/ttv-boxart/66366_IGDB-{width}x{height}.jpg",
        "tags": [
          {
            "id": "a69f7ffb-ddda-4c05-8d7d-f0b24975a2c3",
            "localizedName": "FPS",
            "tagName": "FPS"
          },
          {
            "id": "4d1eaa36-f750-4862-b7e9-d0a13970d535",
            "localizedName": "Action",
            "tagName": "Action"
          }
        ],
        "viewersCount": 961,
        "keyword": "war"
      }
    ]

---
## Directory Structure Tree

    Twitch Categories Scraper/
    ├── src/
    │   ├── main.js
    │   ├── crawler/
    │   │   ├── categoryCrawler.js
    │   │   └── paginationHelper.js
    │   ├── parsers/
    │   │   ├── gameParser.js
    │   │   └── tagParser.js
    │   └── config/
    │       └── input.schema.json
    ├── data/
    │   ├── sample-input.json
    │   └── sample-output.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Market analysts** use it to track trending Twitch categories, so they can identify rising games early.
- **Content creators** use it to plan streams around high-viewer categories, improving reach and engagement.
- **Game studios** use it to analyze audience interest, helping guide marketing and release strategies.
- **Researchers** use it to study genre popularity and viewer behavior over time.

---
## FAQs
**How do I control how many categories are collected per keyword?**
You can define a maximum item limit per keyword in the input configuration, ensuring focused and efficient data collection.

**Does it support multiple keywords in one run?**
Yes, multiple keywords can be provided, and results will be grouped with the keyword that matched each category.

**What formats can the output be used in?**
The structured output is suitable for analytics pipelines, dashboards, spreadsheets, and data warehouses.

**Is the viewer count real-time?**
Viewer counts reflect the live numbers available at the time of collection.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes hundreds of game categories per minute depending on keyword breadth.

**Reliability Metric:** Maintains a high success rate with consistent category and tag extraction.

**Efficiency Metric:** Optimized pagination minimizes redundant requests while maximizing throughput.

**Quality Metric:** Delivers complete game records with accurate viewer counts and tag metadata.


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
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
