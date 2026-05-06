 📰 Multi-Site News Aggregator App

A Python-based GUI application that fetches and displays the latest news headlines from multiple sources like BBC and Reuters in one place.

 Features
🌐 Fetch latest news from:
BBC
Reuters
🧹 Remove duplicate headlines
🔤 Sort news by source
🕒 Add timestamp to each headline
💾 Export data to CSV
🖥️ Simple and user-friendly GUI

---

🛠️ Tech Stack
Python
Tkinter – GUI development
Requests – API calls / web requests
BeautifulSoup – HTML parsing
Pandas – data handling

---

📂 Project Structure
news-aggregator-app/
│
├── app.py              # Main application
├── requirements.txt    # Dependencies
├── README.md           # Project documentation
└── .gitignore

Installation & Setup

Clone the repository
  git clone https://github.com/YOUR-USERNAME/news-aggregator-app.git
  cd news-aggregator-app

Create virtual environment (recommended)
  python -m venv .venv

Activate:
Windows:
  .venv\Scripts\activate

Install dependencies
  pip install -r requirements.txt
  Run the Application
  python app.py

How It Works
  Click Fetch News
  View headlines from multiple sources
  Click Save to CSV to store the data

📊 Output

The app generates a file:

news_data.csv

Containing:

  Source
  Headline
  Timestamp

⚠️ Limitations
  Depends on website structure (may break if sites update HTML)
  Requires internet connection

💡 Future Improvements
  🔎 Search & filter functionality
  🌍 Add more news sources (CNN, NDTV, etc.)
  🔄 Auto-refresh news
  📊 Dashboard-style UI

📁 Export to Excel

👩‍💻 Author

  Nikita Apurva

⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!



```bash
git clone https://github.com/your-username/news-aggregator-app.git
cd news-aggregator-app
