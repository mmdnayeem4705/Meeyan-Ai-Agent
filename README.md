# **Meeyan-Ai-Agent** 🚀

> An AI-powered Twitter (X) automation agent for motivational content — auto-posts inspiring tweets and engages with the community in real-time.

---

## **📌 Overview**

**Meeyan-Ai-Agent** is a fully automated Twitter bot built with **n8n** + **OpenAI** that:

1. **Posts motivational tweets** every 6 hours using GPT-generated content.
2. **Engages with other motivational tweets** by liking, retweeting, and replying in real-time.

It’s designed to grow an inspirational Twitter account on autopilot while maintaining a **human-like and engaging tone**.

---

## **⚡ Features**

* ✅ **Scheduled Motivational Tweets** — Posts original AI-generated content every 6 hours.
* ✅ **Community Engagement** — Searches for #motivation tweets and interacts (like, retweet, reply).
* ✅ **Human-Like Replies** — GPT creates friendly, supportive replies.
* ✅ **Customizable Intervals** — Easily change posting and search frequency.
* ✅ **Rate Limiting Controls** — Avoids triggering Twitter’s spam protection.

---

## **📂 Project Structure**

```
Meeyan-Ai-Agent/
│
├── Engagement with Motivation-Related Tweets.json   # Workflow to engage with tweets
├── Scheduled Motivational Tweet Posting.json        # Workflow to post tweets
├── 1.mp4                                            # Demo video of the bot in action
├── README.md                                        # Project documentation
```

---

## **🛠 Tech Stack**

* **[n8n](https://n8n.io/)** — Workflow automation tool
* **OpenAI GPT-3.5 Turbo** — Generates tweets and replies
* **Twitter API v2** — Posting and engagement
* **Cron Scheduling** — Controls automation timing

---

## **🚀 Setup Instructions**

### 1️⃣ **Clone the Repository**

```bash
git clone https://github.com/mmdnayeem4705/Meeyan-Ai-Agent.git
cd Meeyan-Ai-Agent
```

### 2️⃣ **Install & Run n8n**

* Install globally:

```bash
npm install -g n8n
```

* Start n8n locally:

```bash
n8n
```

> n8n will open in your browser at `http://localhost:5678`

### 3️⃣ **Import the Workflows**

1. Open n8n UI.
2. Click **Import Workflow**.
3. Select either:

   * `Scheduled Motivational Tweet Posting.json` — to post tweets
   * `Engagement with Motivation-Related Tweets.json` — to like/retweet/reply
4. Repeat for the second file.

### 4️⃣ **Configure Credentials**

* **Twitter API Credentials**:

  * Sign up for a **Twitter Developer Account**
  * Get **API Key, API Secret, Access Token, Access Token Secret**
  * Add them in n8n **Twitter Credential Settings**
* **OpenAI API Key**:

  * Get it from [OpenAI API](https://platform.openai.com/)
  * Add it in n8n **OpenAI Credential Settings**

---

## **⚙️ Workflow Details**

### 🔹 **1. Scheduled Motivational Tweet Posting**

* **Trigger:** Every 6 hours (`0 */6 * * *`)
* **Flow:**

  1. OpenAI generates a motivational tweet (≤ 280 chars).
  2. Posts it to Twitter.

---

### 🔹 **2. Engagement with Motivation-Related Tweets**

* **Trigger:** Every 30 minutes (`*/30 * * * *`)
* **Flow:**

  1. Searches for `#motivation` tweets (English, no retweets).
  2. Likes & retweets the latest one.
  3. Generates a short, supportive reply via GPT.
  4. Posts the reply.

---

## **⚠️ Rate Limits**

Default limits in the project:

* Likes: **30/hour**
* Retweets: **20/hour**
* Replies: **15/hour**

You can adjust them inside the workflow settings.

---

## **🎯 Customization**

* Change posting frequency in the **Schedule Trigger** node.
* Modify the search hashtag from `#motivation` to any niche you want.
* Update the OpenAI prompt for different tones/styles.

---

## **📸 Demo**

A short demo video is included in `1.mp4`.

---

## **📜 License**

MIT License — feel free to modify and share.

<img width="1920" height="1080" alt="Screenshot (52)" src="https://github.com/user-attachments/assets/0df8b468-4c7f-4014-a2bb-b68f61ff942a" />
<img width="1920" height="1080" alt="Screenshot (51)" src="https://github.com/user-attachments/assets/c7693162-d548-429c-afad-39ef288630ae" />
<img width="799" height="424" alt="2" src="https://github.com/user-attachments/assets/61b6f028-0e71-4d03-9172-14bc3102fb63" />
<img width="955" height="434" alt="1" src="https://github.com/user-attachments/assets/902dfa74-c449-4098-97e8-f137985c2625" />

---

## **👤 Author**

**M Mohammed Nayeem**

* GitHub: [mmdnayeem4705](https://github.com/mmdnayeem4705)
* LinkedIn: [M Mohammed Nayeem](https://www.linkedin.com/in/mulla-mohammed-nayeem-09b33a361/)

---
