# Web Layers & Boundaries | ওয়েবের স্তর ও সীমানা

Educational guide defining the boundaries between **Surface Web**, **Deep Web**, and **Dark Web** (*Tech Bangladesh 2.0 - Class 105*).

![Three Layers of the Web Iceberg Diagram](./diagram.svg)

---

## 1. Overview & Definitions | পরিচিতি ও সংজ্ঞা

### English
The World Wide Web is commonly divided into three layers based on **accessibility** and **search engine indexing**:
- **Surface Web (Clear Web / Indexed Web):** The publicly visible portion of the internet indexed by standard search engines (such as Google, Bing, and DuckDuckGo). Anyone with a standard browser can access it without authentication.
- **Deep Web:** All web content that is **not indexed** by standard search engines. This includes private dashboards, online banking portals, email inboxes, academic databases, and internal company systems protected by authentication or robots.txt rules.
- **Dark Web:** A small, intentionally hidden subset of the Deep Web hosted on **overlay networks** (such as Tor, I2P, or Freenet). It requires specialized software to access and is designed for strong anonymity and censorship resistance.

### বাংলা
অ্যাক্সেসিবিলিটি (প্রবেশাধিকার) এবং সার্চ ইঞ্জিন ইনডেক্সিং-এর ওপর ভিত্তি করে ওয়ার্ল্ড ওয়াইড ওয়েবকে সাধারণত তিনটি স্তরে ভাগ করা হয়:
- **সারফেস ওয়েব (Surface Web):** ইন্টারনেটের সেই অংশ যা সাধারণ সার্চ ইঞ্জিন (যেমন Google, Bing, DuckDuckGo) দ্বারা ইনডেক্স করা থাকে এবং যেকোনো সাধারণ ব্রাউজার দিয়ে লগইন ছাড়াই দেখা যায়।
- **ডিপ ওয়েব (Deep Web):** ওয়েবের সেই বৃহৎ অংশ যা সার্চ ইঞ্জিনে ইনডেক্স করা হয় না। যেমন—ইমেইল ইনবক্স, অনলাইন ব্যাংকিং পোর্টাল, ব্যক্তিগত ক্লাউড স্টোরেজ, একাডেমিক ডেটাবেস এবং পাসওয়ার্ড-সুরক্ষিত ড্যাশবোর্ড।
- **ডার্ক ওয়েব (Dark Web):** ডিপ ওয়েবের একটি ক্ষুদ্র ও ইচ্ছাকৃতভাবে লুকানো অংশ, যা বিশেষ ওভারলে নেটওয়ার্কে (যেমন Tor, I2P, Freenet) চলে। এটি অ্যাক্সেস করতে বিশেষ সফটওয়্যার প্রয়োজন হয় এবং এটি গোপনীয়তা ও সেন্সরশিপ প্রতিরোধের জন্য তৈরি।

---

## 2. Search Engine Indexing | সার্চ ইঞ্জিন ইনডেক্সিং

- **Surface Web:** Indexed by crawlers/bots via public links and sitemaps.
- **Deep Web:** Blocked from indexing via authentication walls, `robots.txt`, `noindex` meta tags, paywalls, or dynamically generated pages.
- **Dark Web:** Not reachable by standard web crawlers because `.onion` and similar addresses exist only inside overlay routing networks.

---

## 3. Access Methods | অ্যাক্সেস পদ্ধতি

- **Surface Web:** Standard browsers (Chrome, Firefox, Safari, Edge) using HTTP/HTTPS.
- **Deep Web:** Standard browsers with valid credentials, VPNs, API tokens, or institutional access.
- **Dark Web:** Specialized privacy software such as **Tor Browser** (`.onion`), **I2P** (`.i2p`), or **Freenet**.

---

## 4. Real-World Examples (Legitimate Uses) | বাস্তব উদাহরণ (বৈধ ব্যবহার)

### Surface Web
- News portals, Wikipedia, public government websites, e-commerce storefronts, and public GitHub repositories.

### Deep Web
- Personal email accounts (Gmail, Outlook), online banking, medical records portals, university LMS platforms (e.g., Shikkha.dev), private corporate intranets, and subscription databases.

### Dark Web (Legitimate Uses)
- Investigative journalism and whistleblower platforms (e.g., **SecureDrop**).
- Privacy-respecting access to public websites (e.g., **BBC News**, **The New York Times**, and **DuckDuckGo** onion services).
- Human-rights advocacy and censorship circumvention in restricted regions.

---

## 5. Comparison Table | তুলনামূলক ছক

| Feature / বৈশিষ্ট্য | Surface Web | Deep Web | Dark Web |
| :--- | :--- | :--- | :--- |
| **Search Engine Indexing** | Indexed (ইনডেক্সকৃত) | Not indexed (ইনডেক্স করা নয়) | Not indexed (ইনডেক্স করা নয়) |
| **Access Method** | Standard browser | Standard browser + Auth/Login | Overlay software (e.g., Tor, I2P) |
| **Anonymity Level** | Low (কম) | Medium (মাঝারি, প্রাইভেসি) | High (উচ্চ, রাউটিং-ভিত্তিক) |
| **Typical Examples** | Blogs, News, Wikipedia | Banking, Email, LMS portals | SecureDrop, Privacy onion mirrors |
| **Legality** | Legal | Legal (authorized access only) | Tool/network is legal in many regions; illegal acts remain illegal |

---

## 6. Safety & Ethical Boundaries | নিরাপত্তা ও নৈতিক সীমানা

- **Never access unauthorized Deep Web data:** Accessing someone else's account, private portal, or unindexed sensitive files without explicit permission is illegal and unethical.
- **Use official sources:** Only use verified `.onion` addresses from official organizations if exploring legitimate Tor services.
- **Practice operational hygiene:** Keep software updated, avoid downloading untrusted files, never reuse passwords, and avoid illegal marketplaces or harmful content.
- **Respect local laws:** Always comply with applicable national and international cybersecurity laws.

---

## 7. Educational Disclaimer | শিক্ষামূলক দায়মুক্তি ঘোষণা

**English:** This repository is created strictly for **educational purposes** as part of *Tech Bangladesh 2.0 (Class 105)*. It does not encourage, endorse, or provide instructions for illegal activities, unauthorized access, or visiting harmful dark web services.

**বাংলা:** এই রিপোজিটরিটি শুধুমাত্র **শিক্ষামূলক উদ্দেশ্যে** (*Tech Bangladesh 2.0 - Class 105*) তৈরি করা হয়েছে। এটি কোনো ধরনের অবৈধ কার্যক্রম, অননুমোদিত প্রবেশাধিকার বা ক্ষতিকর ডার্ক ওয়েব সেবা ব্যবহারকে উৎসাহিত বা সমর্থন করে না।
