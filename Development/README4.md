Here is the updated code for a Scrollable Feed.
I have duplicated the card structure three times with different data (Casual Scramble, Competitive Match, Practice Round) so you can see how it looks as a list.
The CSS is already set up so the Top Bar stays fixed at the top while you scroll through the matches.
The Code (layout_main_page.html)
<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GolfDate Feed</title>
    <style>
        /* --- Base Setup --- */
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: #f0f2f5;
            margin: 0;
            padding: 0;
            color: #333;
        }

        /* --- Top Navigation (Sticky) --- */
        .top_bar {
            background-color: #ffffff;
            color: #2c3e50;
            padding: 15px 20px;
            font-weight: 800;
            font-size: 1.25rem;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            display: flex;
            justify-content: space-between; /* Space between Title and Menu */
            align-items: center;
            position: sticky; 
            top: 0;
            z-index: 100;
        }
        
        .menu-icon {
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* --- Main Layout --- */
        main {
            padding: 20px;
            max-width: 600px;
            margin: 0 auto;
            padding-bottom: 80px; /* Extra space at bottom for scrolling */
        }

        /* --- The Card Component --- */
        .match-card {
            background: white;
            border-radius: 16px;
            overflow: hidden;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
            margin-bottom: 25px; /* Space between cards */
            transition: transform 0.2s;
        }

        .match-card:active {
            transform: scale(0.98); /* Slight click effect on mobile */
        }

        /* Card Header Variations */
        .card-header {
            padding: 20px;
            color: white;
        }
        
        /* Different colors for different match types */
        .header-scramble { background: linear-gradient(135deg, #27ae60, #2ecc71); } /* Green */
        .header-competitive { background: linear-gradient(135deg, #e74c3c, #c0392b); } /* Red */
        .header-practice { background: linear-gradient(135deg, #3498db, #2980b9); } /* Blue */

        .match-type {
            font-size: 1.2rem;
            font-weight: bold;
            margin: 0;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        .match-subtitle {
            font-size: 0.9rem;
            opacity: 0.95;
            margin-top: 5px;
        }

        /* Card Body */
        .card-body { padding: 0; }

        .info-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 16px 20px;
            border-bottom: 1px solid #f0f0f0;
        }
        
        .label {
            font-weight: 600;
            color: #7f8c8d;
            font-size: 0.9rem;
        }
        
        .value {
            font-weight: 500;
            color: #2c3e50;
            text-align: right;
        }

        .price-tag {
            color: #27ae60;
            font-weight: bold;
            background: #eafaf1;
            padding: 4px 8px;
            border-radius: 6px;
        }

        /* Footer Action */
        .card-actions {
            padding: 15px 20px;
            background-color: #fff;
            border-top: 1px solid #f0f0f0;
        }
        
        .btn-join {
            background-color: #2c3e50;
            color: white;
            border: none;
            padding: 12px;
            border-radius: 12px;
            font-size: 1rem;
            font-weight: bold;
            width: 100%;
            cursor: pointer;
        }
    </style>
</head>
<body>

<div class="top_bar">
    <span>GolfDate ⛳</span>
    <span class="menu-icon">≡</span>
</div>

<main>
    
    <div class="match-card">
        <div class="card-header header-scramble">
            <h2 class="match-type">Casual Scramble</h2>
            <div class="match-subtitle">Hosted by: Mike & Sarah</div>
        </div>
        <div class="card-body">
            <div class="info-row">
                <div class="label">📅 When</div>
                <div class="value">Sat, Oct 24 @ 9:00 AM</div>
            </div>
            <div class="info-row">
                <div class="label">📍 Where</div>
                <div class="value">Pebble Creek GC</div>
            </div>
            <div class="info-row">
                <div class="label">💰 Cost</div>
                <div class="value price-tag">$45.00</div>
            </div>
        </div>
        <div class="card-actions">
            <button class="btn-join">Request to Join</button>
        </div>
    </div>

    <div class="match-card">
        <div class="card-header header-competitive">
            <h2 class="match-type">Competitive Skins</h2>
            <div class="match-subtitle">Hosted by: Kyle2501</div>
        </div>
        <div class="card-body">
            <div class="info-row">
                <div class="label">📅 When</div>
                <div class="value">Sun, Oct 25 @ 7:30 AM</div>
            </div>
            <div class="info-row">
                <div class="label">📍 Where</div>
                <div class="value">Troon North</div>
            </div>
            <div class="info-row">
                <div class="label">💰 Cost</div>
                <div class="value price-tag">$120.00</div>
            </div>
        </div>
        <div class="card-actions">
            <button class="btn-join">Request to Join</button>
        </div>
    </div>

    <div class="match-card">
        <div class="card-header header-practice">
            <h2 class="match-type">Range & 9 Holes</h2>
            <div class="match-subtitle">Hosted by: New Golfer Group</div>
        </div>
        <div class="card-body">
            <div class="info-row">
                <div class="label">📅 When</div>
                <div class="value">Tue, Oct 27 @ 4:00 PM</div>
            </div>
            <div class="info-row">
                <div class="label">📍 Where</div>
                <div class="value">TopGolf / Muni</div>
            </div>
            <div class="info-row">
                <div class="label">💰 Cost</div>
                <div class="value price-tag">$25.00</div>
            </div>
        </div>
        <div class="card-actions">
            <button class="btn-join">Request to Join</button>
        </div>
    </div>

</main>

</body>
</html>

How to use this with Python (Backend)
Since this is a static HTML file right now, you have to manually copy-paste the cards.
Eventually, if you connect this to a Python backend (like Flask or Django), you would delete Cards 2 and 3, and instead use a Loop to generate them automatically from your database.
Example Logic (Concept):
# Pseudo-code for later
{% for match in matches %}
   <div class="match-card">
       <div class="card-header"> {{ match.type }} </div>
       ...
       <div class="value"> {{ match.price }} </div>
   </div>
{% endfor %}

Would you like me to create a simple Python script that generates this HTML file dynamically using a list of data?
