# Restaurant Price Intelligence Dashboard

A real-time competitor pricing analytics dashboard for restaurants. Monitor competitor prices, analyze market trends, and get AI-powered pricing recommendations.

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.0+-red.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## Features

- **Real-time Price Tracking** - Monitor competitor pricing across multiple restaurants
- **Interactive Dashboard** - Professional dark-themed UI with responsive design
- **Price Visualizations** - Line charts for trends, bar charts for competitor comparison
- **Smart Recommendations** - AI-powered pricing suggestions based on market data
- **Multiple Strategies** - Support for competitive, undercut, and premium pricing strategies
- **Indian Cuisine Focus** - Tracks 16 popular Indian dishes across 6 restaurants

## Tech Stack

- **Frontend**: Streamlit
- **Visualization**: Plotly Express
- **Data Processing**: Pandas
- **Styling**: Custom CSS with glassmorphism design

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Restaurant_Competitor_Price_Watcher.git
   cd Restaurant_Competitor_Price_Watcher
   ```

2. **Create virtual environment**
   ```bash
   python -m venv .venv
   ```

3. **Activate virtual environment**
   - Windows:
     ```bash
     .venv\Scripts\activate
     ```
   - macOS/Linux:
     ```bash
     source .venv/bin/activate
     ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. **Run the dashboard**
   ```bash
   streamlit run dashboard.py
   ```

2. **Open in browser**
   - Navigate to `http://localhost:8501`

3. **Using the Dashboard**
   - Select a dish from the dropdown menu
   - Enter your price and rating
   - Choose a pricing strategy (competitive/undercut/premium)
   - Click "Generate Recommendation" for AI-powered pricing suggestions

## Project Structure

```
Restaurant_Competitor_Price_Watcher/
├── dashboard.py          # Main Streamlit dashboard application
├── scraper.py            # Web scraper for competitor data
├── analysis.py           # Data analysis utilities
├── recommendation.py     # Price recommendation engine
├── requirements.txt      # Python dependencies
├── README.md             # Project documentation
├── data/
│   ├── competitor_data.csv    # Competitor pricing data
│   └── analysis_summary.csv   # Analysis results
├── images/               # Dish images for the dashboard
│   ├── biryani.jpg
│   ├── paneer_butter.jpg
│   ├── butter_chicken.jpg
│   └── ...
└── mock_pages/           # Mock HTML pages for testing
    ├── day1.html
    └── day2.html
```

## Data Format

The `competitor_data.csv` file should contain the following columns:

| Column | Type | Description |
|--------|------|-------------|
| date | string | Day identifier (e.g., "day1", "day2") |
| restaurant_name | string | Name of the competitor restaurant |
| dish_name | string | Name of the dish |
| price | float | Price in INR (₹) |
| rating | float | Customer rating (1.0 - 5.0) |

## Tracked Dishes

| Category | Dishes |
|----------|--------|
| Biryani | Veg Biryani, Hyderabadi Chicken Biryani |
| Curries | Paneer Butter Masala, Butter Chicken, Dal Makhani |
| Dosa | Masala Dosa, Paneer Dosa, Mysore Masala Dosa, Rava Dosa |
| Tandoor | Paneer Tikka, Chicken Tikka, Tandoori Roti, Garlic Naan |
| Street Food | Chole Bhature, Aloo Paratha, Pav Bhaji, Samosa Chaat |

## Tracked Restaurants

- Spice Garden
- Punjab Grill
- Biryani Blues
- Dosa Plaza
- Tandoor Nights
- Chole Bhature House

## Pricing Strategies

1. **Competitive** - Match market average pricing
2. **Undercut** - Price below competitors to gain market share
3. **Premium** - Price above market for high-quality positioning

## Screenshots

### Dashboard Overview
The dashboard features a modern dark theme with orange/gold accents, real-time KPI cards, and interactive charts.

### Key Metrics
- Market Average Price
- Lowest Competitor Price
- Highest Competitor Price
- Your Price Difference

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Built for Hackathon 2026
- Powered by Streamlit and Plotly
- Images sourced from Pexels

---

