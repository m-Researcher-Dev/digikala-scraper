<div align="center">

<img src="assets/digikala-selenium-banner.svg" alt="digikala-scraper project banner" width="100%">

</div>

<div align="center">

# 🖥️ Digikala Laptop Scraper — Selenium Edition

**A Streamlit interface for collecting laptop listings from Digikala with Selenium-based browser automation.**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org/)
[![Selenium](https://img.shields.io/badge/Selenium-Browser%20Automation-43B02A?style=for-the-badge&logo=selenium&logoColor=white)](https://www.selenium.dev/)
[![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)

</div>

---

## 🇬🇧 Overview

This project extracts laptop listings from Digikala using Selenium and presents the workflow through a Streamlit application. It is the earlier Selenium-based implementation; a separate repository contains the Playwright edition.

### Features

- Streamlit-based interface
- Selenium browser automation
- Edge/WebDriver setup helpers
- Configurable listing-page range
- Product data export to Excel
- Browser and process cleanup helpers

### Preview

<div align="center">
<img src="screenshot.png" alt="Digikala Selenium scraper application preview" width="92%">
</div>

### Quick start

```bash
git clone https://github.com/m-Researcher-Dev/digikala-scraper.git
cd digikala-scraper
python -m venv .venv
# Activate the virtual environment, then:
pip install selenium streamlit openpyxl pandas psutil requests
streamlit run project_1.py
```

### Main files

| File | Purpose |
|---|---|
| `project_1.py` | Streamlit application and scraping workflow |
| `selenium_setting.py` | Selenium and browser setup helpers |
| `kill_browser.py` | Browser process cleanup |
| `screenshot.png` | Application preview |

### Related implementation

[Digikala Laptop Scraper — Playwright Edition](https://github.com/m-Researcher-Dev/digikala-playwright-scraper) is a separate implementation using Playwright and a modular callback-based scraping layer.

### Limitations

- Selectors and browser setup depend on the current Digikala page structure.
- WebDriver and browser compatibility can change over time.
- Use responsibly and respect the target website's terms and rate limits.

---

## 🇮🇷 معرفی فارسی

این نسخه قدیمی‌تر اسکرپر لپ‌تاپ دیجی‌کالا است که با **Selenium** و رابط **Streamlit** توسعه داده شده است. برنامه فهرست لپ‌تاپ‌ها را جمع‌آوری کرده و امکان خروجی گرفتن از داده‌ها را فراهم می‌کند.

### قابلیت‌ها

- رابط کاربری Streamlit
- خودکارسازی مرورگر با Selenium
- ابزارهای راه‌اندازی Edge و WebDriver
- تعیین بازه صفحات برای جمع‌آوری
- خروجی Excel
- مدیریت و پاک‌سازی پردازش مرورگر

### نصب و اجرا

```bash
git clone https://github.com/m-Researcher-Dev/digikala-scraper.git
cd digikala-scraper
python -m venv .venv
pip install selenium streamlit openpyxl pandas psutil requests
streamlit run project_1.py
```

نسخه جدیدتر و مستقل مبتنی بر Playwright در مخزن [digikala-playwright-scraper](https://github.com/m-Researcher-Dev/digikala-playwright-scraper) قرار دارد.

</div>


---

## License

No open-source license is currently provided in this repository. Please contact the author before reusing, modifying, or redistributing the project.
