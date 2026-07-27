**Blog Documentation** [【Edge Extension Release】Export all Bilibili comments with one click!](https://ldyer.top/2025/09/23/B%E7%AB%99%E6%89%A9%E5%B1%95/)
**Xiaohongshu Extension** [xhs-comments-extension](https://github.com/1dyer/xhs-comments-extension)

# 1. Showcase

## 1.1 User Interface

![alt text](image/image.webp)

## 1.2 Export Results

**Private information has been mosaic-processed**

![alt text](image/image-1.webp)

# 2. User Guide

## 2.1 Installing the Extension

First, open the Edge browser, click **Extensions** -> **Get Microsoft Edge Extensions** 

![alt text](image/image-2.webp)

Search for `一键获取B站评论` (Get Bilibili Comments with One Click)

![alt text](image/image-3.webp)

Or visit the link directly: [一键获取B站评论](https://microsoftedge.microsoft.com/addons/detail/%E4%B8%80%E9%94%AE%E8%8E%B7%E5%8F%96b%E7%AB%99%E8%AF%84%E8%AE%BA/kglihmdhlbhnbmfjbeiilabnnfjacdpl)

Once on the extension page, click `Get`

![alt text](image/image-4.webp)

![alt text](image/image-5.webp)

After successful acquisition, this page will pop up:

![alt text](image/image-6.webp)

Due to Edge's extension update mechanism, you need to confirm if the downloaded version is correct. Generally, the version number must be at least `2.2` to meet requirements. Therefore, go to your extensions page to check the version.

Click **Extensions** -> **Manage Extensions**, or visit `edge://extensions/` directly.

![alt text](image/image-7.webp)

Once on the page, check your version number.

![alt text](image/image-8.webp)

As seen in the image, the downloaded version is `2.1`, which does not meet the requirements. You need to scroll up and click the `Update` button to pull the latest version. If your version is not `2.1`, it is still recommended to do this to ensure you have the latest version.

![alt text](image/image-9.webp)

Once the update is complete, you will find that the current extension is the latest. The installation process is now complete.

![alt text](image/image-10.webp)

<font size=6>**Lastly, don't forget to give this extension a five-star rating~⭐️⭐️⭐️⭐️⭐️**</font>

## 2.2 Detailed Usage

You can go to any `Video`, `Anime (Bangumi)`, or `Dynamic` (post) page (provided you are logged in). A crawling interface (collapsed state) will appear in the bottom left corner.

![alt text](image/image-11.webp)

Click it to expand:

![alt text](image/image-12.webp)

Click `Start Crawling` to scrape all comments on the current page.

![alt text](image/image-13.webp)

Click the `Pause` button to pause the current crawling process. If you click `Download CSV` at this time, it will download the comments crawled so far.

Clicking `Continue` will resume the data crawling.

After clicking `Download CSV`, all currently crawled comments will be downloaded. For anime and videos, the filename is `VideoTitle.csv`; for dynamics, it is `UP주Nickname.csv`.

![alt text](image/image-14.webp)

# 3. FAQs

- **Why doesn't it work on Chrome?**

> It does work on Chrome, but it requires manual packaging and uploading of the extension. Because I do not have a Visa card, I cannot register as a Chrome Developer, so I haven't uploaded it to the Chrome Web Store...

- **What is the crawling speed?**

> Generally, the speed depends on your network connection. However, to avoid anti-scraping mechanisms caused by excessive speed, the author has implemented artificial speed limits: basically **resting for 5 seconds every 100 comments** and **30 seconds every 1000 comments**. This minimizes the risk of triggering anti-scraping mechanisms and reduces the load on Bilibili's servers (we must be law-abiding and not harm Bilibili's interests).

- **Can comments from all pages be crawled?**

> Crawlable ranges generally include Dynamics, Videos, and Anime. Note that if a Dynamic is a **forwarded video**, it cannot be crawled.

# 4. Usage Scenarios

**Please read and understand all of the following content carefully before using this software. Once you download, install, run, or use this software in any way, it means you fully understand, agree to, and accept all terms of this statement. If you do not agree with any content of this statement, please stop using and uninstall the software immediately.**

## 4.1 Nature and Purpose Statement

This software is a `technical tool` designed to use `legal and compliant` technical means to assist **Bilibili video/column bloggers** in conveniently exporting and managing comment data under their own published content. **This software does not provide any functionality to bypass platform access restrictions or obtain non-public data.**

Users must be the original blogger of the Bilibili video or column from which they wish to export comments, or have obtained explicit written authorization from the blogger. **It is strictly forbidden to export and analyze comment data from any account that is not your own or for which you are not authorized.**

## 4.2 Limited Use

**Please note that all data obtained by the program is public data provided by Bilibili users and does not involve specific user privacy. This program is merely a public data export tool and does not steal or process data.**

**Exported data is limited to the following purposes:**

- `Blogger Self-Analysis:`
Used by bloggers to statistically analyze their own content traffic, fan demographics, and interaction trends to optimize content strategies.

- `Academic Research:`
Used for scientific research that complies with academic ethics and norms, such as studies in communication, sociology, psychology, journalism, data science, etc. When conducting such research, users are responsible for ensuring that their research activities comply with relevant laws, regulations, and the ethical review requirements of their academic institution.

## 4.3 User Warnings and Prohibitions

- **When using this software and the exported data, you must strictly abide by the following regulations, otherwise you may face legal risks:**

- `Compliance with Platform Regulations:`
You must strictly abide by the **"Bilibili Bullet Chat Network User Agreement," "Bilibili Community Guidelines,"** and all related platform rules. Any data scraping behavior using this software must not place an excessive burden or interference on Bilibili's platform services; otherwise, your account may be banned by the platform. The developer and provider of this software are **not responsible** for any consequences resulting from the user's violation of platform regulations.

- `Respect for User Privacy and Data Security:`
Anonymization and Desensitization: Before publicly sharing, publishing research reports, or disseminating data in any form, the exported comment data must undergo strict **anonymization and desensitization**. This means completely removing all personally identifiable information, including but not limited to Bilibili usernames, UIDs, avatars, personal bios, and any other content that could directly or indirectly locate a specific individual.

- **Malicious Use Prohibited: Using data for the following purposes is strictly forbidden:**

  - Harassment, personal attacks, cyberbullying, or doxxing of any user.
  - Commercial marketing or sending spam advertisements.
  - Any illegal, fraudulent, defamatory, or infringing activities against the legitimate rights and interests of others.
  - Training artificial intelligence models, unless explicit authorization has been obtained from the data subjects.

**You must ensure that the use of data complies with the requirements of the laws and regulations of your country/region and the People's Republic of China, especially the "Cybersecurity Law of the PRC," "Data Security Law of the PRC," and the "Personal Information Protection Law (PIPL) of the PRC." You bear full responsibility for the legality of the processing, storage, and use of the data.**

---

# 5. Disclaimer

**Data Accuracy and Completeness**

This software is provided "as is." The developer does not guarantee that the data exported through this software is free from defects in terms of accuracy, completeness, and timeliness. Data may contain errors or omissions due to network latency, changes in platform interfaces, or other force majeure factors.

**Exemption of Legal Liability**

The developer of this software (hereinafter referred to as "we") shall not be liable for any direct, indirect, incidental, special, or punitive damages resulting from the user's use of this software and the exported data. This includes but is not limited to:

- Account bans or other losses resulting from the user's violation of Bilibili platform regulations.
- Any legal disputes, claims, or penalties caused by the user's failure to properly safeguard or handle data, leading to data leakage or misuse.
- Any disputes arising between users or between users and third parties due to data usage.
- Any losses caused by software vulnerabilities, service interruptions, or cessation of updates.

**Technical Risks**

Users should independently bear the technical risks that may arise from using this software (such as compatibility issues, system crashes, etc.) and perform their own data backups. We reserve the right to update, modify, or terminate the software's services without prior notice.

**Academic Ethical Responsibility**

If the data is used for academic research, the user (researcher) must independently bear all ethical responsibilities during the research process, including but not limited to obtaining approval from the ethics committee of their institution and ensuring that data processing methods comply with academic norms. This software is only a data acquisition tool and does not provide any ethical or methodological endorsement.

# 6. Core Code

## 6.1 Blog Documentation Address

[【Edge Extension Release】Export all Bilibili comments with one click!](https://ldyer.top/2025/09/23/B%E7%AB%99%E6%89%A9%E5%B1%95/)

## 6.2 Python Source Code

I independently designed and implemented the complete Python code for this program, and then used an AI large model to encapsulate the Python code into browser extension files. Below is the link to the Python source code from the previous blog:

[bilibili-comment-crawler](https://github.com/1dyer/bilibili-comment-crawler)
