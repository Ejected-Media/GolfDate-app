Here is a complete Python script that generates your HTML file dynamically.
This script separates your Data (the match info) from your Design (the HTML/CSS). This means you can add 100 matches to the list, and the script will automatically create 100 cards for you without you ever touching the HTML code again.
The Python Generator Script
Save this code as generate_feed.py and run it. It will create a file named index.html.
import os

# --- 1. THE DATA ---
# In a real app, this would come from a database like SQLite or PostgreSQL.
matches = [
    {
        "type": "Casual Scramble",
        "host": "Mike & Sarah",
        "date": "Sat, Oct 24 @ 9:00 AM",
        "location": "Pebble Creek GC",
        "cost": "$45.00",
        "theme": "header-scramble", # Corresponds to CSS class
        "why": "Networking"
    },
    {
        "type": "Competitive Skins",
        "host": "Kyle2501",
        "date": "Sun, Oct 25 @ 7:30 AM",
        "location": "Troon North",
        "cost": "$120.00",
        "theme": "header-competitive",
        "why": "Serious Play"
    },
    {
        "type": "Range & 9 Holes",
        "host": "New Golfer Group",
        "date": "Tue, Oct 27 @ 4:00 PM",
        "location": "TopGolf / Muni",
        "cost": "$25.00",
        "theme": "header-practice",
        "why": "Practice"
    },
    {
        "type": "Charity Tournament",
        "host": "Local Rotary Club",
        "date": "Fri, Nov 2 @ 8:00 AM",
        "location": "Phoenician Golf Club",
        "cost": "$200.00",
        "theme": "header-scramble",
        "why": "Fundraiser"
    }
]

# --- 2. THE CARD TEMPLATE ---
# This is the HTML for a single card, using {placeholders} for data.
card_template = """
    <div class="match-card">
        <div class="card-header {theme}">
            <h2 class="match-type">{type}</h2>
            <div class="match-subtitle">Hosted by: {host}</div>
        </div>
        <div class="card-body">
            <div class="info-row">
                <div class="label">📅 When</div>
                <div class="value">{date}</div>
            </div>
            <div class="info-row">
                <div class="label">📍 Where</div>
                <div class="value">{location}</div>
            </div>
            <div class="info-row">
                <div class="label">📝 Why</div>
                <div class="value">{why}</div>
            </div>
            <div class="info-row">
                <div class="label">💰 Cost</div>
                <div class="value price-tag">{cost}</div>
            </div>
        </div>
        <div class="card-actions">
            <button class="btn-join">Request to Join</button>
        </div>
    </div>
"""

# --- 3. THE MAIN PAGE WRAPPER ---
# The top and bottom of the HTML file.
html_head = """
<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GolfDate Feed</title>
    <style>
        body { font-family: -apple-system, system-ui, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif; background-color: #f0f2f5; margin: 0; padding: 0; color: #333; }
        .top_bar { background-color: #ffffff; color: #2c3e50; padding: 15px 20px; font-weight: 800; font-size: 1.25rem; box-shadow: 0 2px 4px rgba(0,0,0,0.05); display: flex; justify-content: space-between; align-items: center; position: sticky; top: 0; z-index: 100; }
        main { padding: 20px; max-width: 600px; margin: 0 auto; padding-bottom: 80px; }
        .match-card { background: white; border-radius: 16px; overflow: hidden; box-shadow: 0 4px 12px rgba(0,0,0,0.08); margin-bottom: 25px; transition: transform 0.2s; }
        .match-card:active { transform: scale(0.98); }
        .card-header { padding: 20px; color: white; }
        .header-scramble { background: linear-gradient(135deg, #27ae60, #2ecc71); }
        .header-competitive { background: linear-gradient(135deg, #e74c3c, #c0392b); }
        .header-practice { background: linear-gradient(135deg, #3498db, #2980b9); }
        .match-type { font-size: 1.2rem; font-weight: bold; margin: 0; text-transform: uppercase; letter-spacing: 1px; }
        .match-subtitle { font-size: 0.9rem; opacity: 0.95; margin-top: 5px; }
        .info-row { display: flex; justify-content: space-between; align-items: center; padding: 16px 20px; border-bottom: 1px solid #f0f0f0; }
        .label { font-weight: 600; color: #7f8c8d; font-size: 0.9rem; }
        .value { font-weight: 500; color: #2c3e50; text-align: right; }
        .price-tag { color: #27ae60; font-weight: bold; background: #eafaf1; padding: 4px 8px; border-radius: 6px; }
        .card-actions { padding: 15px 20px; background-color: #fff; border-top: 1px solid #f0f0f0; }
        .btn-join { background-color: #2c3e50; color: white; border: none; padding: 12px; border-radius: 12px; font-size: 1rem; font-weight: bold; width: 100%; cursor: pointer; }
    </style>
</head>
<body>
<div class="top_bar">
    <span>GolfDate ⛳</span>
    <span>≡</span>
</div>
<main>
"""

html_footer = """
</main>
</body>
</html>
"""

# --- 4. GENERATION LOGIC ---
print("Generating GolfDate Feed...")

# Loop through the data and create the HTML for each card
all_cards_html = ""
for match in matches:
    # f-string replacement
    card_html = card_template.format(
        type=match["type"],
        host=match["host"],
        date=match["date"],
        location=match["location"],
        cost=match["cost"],
        theme=match["theme"],
        why=match["why"]
    )
    all_cards_html += card_html

# Combine everything
full_page_html = html_head + all_cards_html + html_footer

# Write to file
with open("index.html", "w", encoding="utf-8") as f:
    f.write(full_page_html)

print(f"Success! Created index.html with {len(matches)} matches.")

How to Use It
 * Make sure you have Python installed.
 * Save the code above as generate_feed.py.
 * Run it in your terminal: python generate_feed.py.
 * Open the newly created index.html file in your browser.
Would you like me to show you how to host this index.html file on GitHub Pages so you can view it on your actual phone right now?
