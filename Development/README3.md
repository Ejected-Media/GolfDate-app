Here is the Card-based version of your layout.
This style is standard for mobile apps (like Instagram, Tinder, or Airbnb). Instead of a rigid spreadsheet look, each match appears as a distinct "Card" that is easy to tap and read on a phone.
The Code (layout_main_page.html)
You can copy and paste this directly into your file.
<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GolfDate App - Match Details</title>
    <style>
        /* --- Base Setup --- */
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: #f0f2f5; /* Light Grey Background */
            margin: 0;
            padding: 0;
            color: #333;
        }

        /* --- Top Navigation --- */
        .top_bar {
            background-color: #ffffff;
            color: #2c3e50;
            padding: 15px 20px;
            font-weight: 800;
            font-size: 1.25rem;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            display: flex;
            align-items: center;
            justify-content: center;
            position: sticky; /* Stays at top when scrolling */
            top: 0;
            z-index: 100;
        }

        /* --- Main Layout --- */
        main {
            padding: 20px;
            max-width: 600px; /* Prevents card from getting too wide on desktop */
            margin: 0 auto;
        }

        /* --- The Card Component --- */
        .match-card {
            background: white;
            border-radius: 16px;
            overflow: hidden; /* Clips content to rounded corners */
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
            margin-bottom: 20px;
        }

        /* Card Header (The "What") */
        .card-header {
            background: linear-gradient(135deg, #27ae60, #2ecc71); /* Golf Green Gradient */
            color: white;
            padding: 20px;
        }
        .match-type {
            font-size: 1.2rem;
            font-weight: bold;
            margin: 0;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        .match-subtitle {
            font-size: 0.9rem;
            opacity: 0.9;
            margin-top: 5px;
        }

        /* Card Body (The Details) */
        .card-body {
            padding: 0;
        }

        .info-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 16px 20px;
            border-bottom: 1px solid #f0f0f0;
        }
        .info-row:last-child {
            border-bottom: none;
        }

        .label {
            font-weight: 600;
            color: #7f8c8d;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .value {
            font-weight: 500;
            color: #2c3e50;
            text-align: right;
        }

        /* Special highlight for Price */
        .price-tag {
            color: #27ae60;
            font-weight: bold;
            background: #eafaf1;
            padding: 4px 8px;
            border-radius: 6px;
        }

        /* --- Footer/Action Area --- */
        .card-actions {
            padding: 20px;
            background-color: #fff;
            border-top: 1px solid #f0f0f0;
            text-align: center;
        }
        
        .btn-join {
            background-color: #2c3e50;
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 25px;
            font-size: 1rem;
            font-weight: bold;
            width: 100%;
            cursor: pointer;
            transition: background 0.2s;
        }
        .btn-join:hover {
            background-color: #34495e;
        }

    </style>
</head>
<body>

<div class="top_bar">
    GolfDate ⛳
</div>

<main>
    
    <div class="match-card">
        
        <div class="card-header">
            <h2 class="match-type">Casual Scramble</h2> <div class="match-subtitle">Hosted by: Player List</div>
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
                <div class="label">📝 Why</div>
                <div class="value">Networking & Drinks</div>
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
    </main>

</body>
</html>

What Changed?
 * Flexbox Layout: I replaced the <table> with <div>s using Flexbox (display: flex). This ensures that on a small phone, the "Label" (left) and "Value" (right) stay perfectly aligned without squishing.
 * Visual Hierarchy:
   * The "What" is now the header of the card with a green background, making it the first thing the user sees.
   * The "Price" gets a specific green pill-style highlight (.price-tag) because that is usually the piece of info users look for second.
 * Action Button: I added a "Request to Join" button at the bottom. In a real app, you need a Call to Action (CTA) for the user to actually do something with the data.
Would you like me to show you how to duplicate this card so you can display a list of multiple matches (e.g., a scrollable feed)?
