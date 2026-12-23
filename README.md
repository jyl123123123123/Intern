# Internship Projects

Weekly exercises from an internship, November to December 2025: web scraping, MySQL storage, a Flask and React chart dashboard, and a neural network written from scratch.

## Projects

| Path | What it does | Built with |
| --- | --- | --- |
| `baiduHotSearch.py` | Scrapes Baidu's trending searches and saves them to a text file and MySQL | Requests, lxml |
| `helper.py` | Small MySQL helper class used by the Baidu scraper | MySQL Connector |
| `douban/` | Scrapes the first 100 movies of Douban's Top 250 into MySQL | Beautiful Soup, SQLAlchemy |
| `week4/backend/` | API that serves movie statistics as chart configurations | Flask, PyMySQL |
| `movie-dashboard/` | Web page that displays those charts | React, Vite, ECharts |
| `myapp/` | Practice page for sending GET and POST requests to a backend | Create React App, Axios |
| `ML/` | Three-layer neural network that classifies MNIST digits | NumPy |

## Movie dashboard

The scraper, API, and dashboard work together:

```
Douban → douban/ → MySQL → week4/backend/ → movie-dashboard/
```

### Requirements

- Python 3.10+
- Node.js 20.19+ or 22.12+
- MySQL

```bash
pip install requests lxml beautifulsoup4 sqlalchemy pymysql flask flask-cors mysql-connector-python python-dotenv numpy
```

Copy `.env.example` to `.env` in the repository root and set your MySQL account there, including `MYSQL_PASSWORD`. All scripts read their connection settings from this file. It is ignored by Git, so do not put credentials in the code.

### Run

Run each step from the repository root.

1. Scrape the movies. This creates the database (`test` by default) and `movies` table if needed. Requests are deliberately spaced out, so it takes several minutes.

   ```bash
   python -m douban.main
   ```

2. Start the API at `http://127.0.0.1:5000`.

   ```bash
   python week4/backend/app.py
   ```

3. In another terminal, start the dashboard. Install the root packages too, because the dashboard uses Axios and ECharts from there.

   ```bash
   npm install
   cd movie-dashboard
   npm install
   npm run dev
   ```

### API

| Endpoint | Returns |
| --- | --- |
| `GET /ping` | Health check |
| `GET /api/chart/rating_distribution` | Bar chart of movies by rating range |
| `GET /api/chart/movies_per_year` | Line chart of movies by release year |

## Baidu trending searches

Set up `.env` as described above, then create the table the script writes to in your configured database:

```sql
CREATE TABLE hotsearch (
  id INT PRIMARY KEY,
  hot_rank INT,
  entry VARCHAR(255)
);
```

```bash
python baiduHotSearch.py
```

The script always inserts IDs starting from 1, so empty the table before running it again.

## MNIST neural network

A fully connected network with 784 input, 200 hidden, and 10 output nodes. It uses sigmoid activation and backpropagation, implemented with NumPy only.

The dataset is not included. Place `mnist_train.csv` and `mnist_test.csv` in `ML/`, with the label in the first column, 784 pixel values after it, and no header row. Then run:

```bash
cd ML
python mnist_nn_from_book.py
```

It trains for 5 epochs, prints the test accuracy after each one, and saves the weights to `mnist_nn_book_style_weights.npz`. Trained weights are already included.

## Notes

- `myapp/` expects a backend with `/参数` and `/参数post` routes, which is not in this repository.
- The scrapers depend on the current page structure of Baidu and Douban and may stop working if it changes.
