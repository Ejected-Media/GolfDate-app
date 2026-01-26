Here is the code to add a Mobile Bottom Navigation Bar that actually works.
This allows users to tap "Matches" to see the game feed, or "Players" to see the buddy list, instantly without reloading the page.
1. Update CSS (Add to <style>)
This creates a bar fixed to the bottom of the screen.
/* --- Bottom Navigation Bar --- */
.bottom-nav {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: #ffffff;
    border-top: 1px solid #e0e0e0;
    display: flex;
    justify-content: space-around; /* Spreads buttons evenly */
    padding: 10px 0;
    box-shadow: 0 -2px 10px rgba(0,0,0,0.05);
    z-index: 1000;
}

.nav-item {
    text-align: center;
    color: #95a5a6;
    font-size: 0.8rem;
    cursor: pointer;
    flex: 1; /* Each button takes equal width */
}

/* The active tab gets a different color */
.nav-item.active {
    color: #27ae60; /* Golf Green */
    font-weight: bold;
}

.nav-icon {
    font-size: 1.5rem;
    display: block;
    margin-bottom: 2px;
}

2. Update HTML Body (Add the Bar)
Paste this at the very bottom of your <body>, right before the <script> tag.
<div class="bottom-nav">
    <div class="nav-item active" onclick="switchTab('matches', this)">
        <span class="nav-icon">⛳</span>
        <span>Matches</span>
    </div>
    
    <div class="nav-item" onclick="switchTab('players', this)">
        <span class="nav-icon">👥</span>
        <span>Players</span>
    </div>

    <div class="nav-item" onclick="switchTab('profile', this)">
        <span class="nav-icon">👤</span>
        <span>Profile</span>
    </div>
</div>

3. Update JavaScript (Handle Switching)
Replace your previous script with this Master Controller. It handles switching tabs and loading the correct data.
// Global Function to Handle Tab Switching
function switchTab(tabName, clickedElement) {
    // 1. Update the Visuals (Active State)
    document.querySelectorAll('.nav-item').forEach(item => {
        item.classList.remove('active');
    });
    clickedElement.classList.add('active');

    // 2. Load the Content
    if (tabName === 'matches') {
        loadMatches();
    } else if (tabName === 'players') {
        loadPlayers();
    } else if (tabName === 'profile') {
        loadProfile();
    }
}

// --- Data Loader: MATCHES ---
async function loadMatches() {
    const container = document.getElementById('match-container');
    container.innerHTML = '<div style="text-align:center; padding:20px;">Loading Matches...</div>';
    
    try {
        const response = await fetch('/api/matches'); // Hits your Go API
        const matches = await response.json();

        container.innerHTML = ''; // Clear loading text

        matches.forEach(match => {
            const cardHTML = `
                <div class="match-card">
                    <div class="card-header ${match.Theme}">
                        <h2 class="match-type">${match.Type}</h2>
                        <div class="match-subtitle">Hosted by: ${match.Host}</div>
                    </div>
                    <div class="card-body">
                        <div class="info-row"><div class="label">📅 When</div><div class="value">${match.Date}</div></div>
                        <div class="info-row"><div class="label">📍 Where</div><div class="value">${match.Location}</div></div>
                        <div class="info-row"><div class="label">💰 Cost</div><div class="value price-tag">${match.Cost}</div></div>
                    </div>
                    <div class="card-actions">
                        <button class="btn-join">Request to Join</button>
                    </div>
                </div>`;
            container.innerHTML += cardHTML;
        });
    } catch (e) { container.innerHTML = '<p>Error loading matches.</p>'; }
}

// --- Data Loader: PLAYERS ---
async function loadPlayers() {
    const container = document.getElementById('match-container');
    container.innerHTML = '<div style="text-align:center; padding:20px;">Loading Directory...</div>';

    try {
        const response = await fetch('/api/players'); // Hits your Go API
        const players = await response.json();

        container.innerHTML = '<h2 style="padding-left:10px;">Player Directory</h2>';

        players.forEach(player => {
            const playerHTML = `
                <div class="player-card">
                    <div class="avatar">${player.Avatar}</div>
                    <div class="player-info">
                        <div class="player-name">${player.Name}</div>
                        <div class="player-details">📍 ${player.Location}</div>
                    </div>
                    <div class="handicap-tag">HCP: ${player.Handicap}</div>
                </div>`;
            container.innerHTML += playerHTML;
        });
    } catch (e) { container.innerHTML = '<p>Error loading players.</p>'; }
}

// --- Data Loader: PROFILE (Static for now) ---
function loadProfile() {
    const container = document.getElementById('match-container');
    container.innerHTML = `
        <div style="background:white; padding:20px; border-radius:12px; text-align:center;">
            <div style="width:80px; height:80px; background:#2c3e50; color:white; border-radius:50%; margin:0 auto; display:flex; justify-content:center; align-items:center; font-size:2rem;">ME</div>
            <h2>My Profile</h2>
            <p>Handicap: 18.2</p>
            <button class="btn-join" style="margin-top:10px;">Edit Settings</button>
        </div>
    `;
}

// Default Load
window.onload = loadMatches;

Summary of Progress
 * Frontend: You now have a Single Page App (SPA) feel. You can tap tabs at the bottom to switch views instantly.
 * Backend: Your Go server provides the data via /api/matches and /api/players.
Next Step?
Do you want to add the "Google Maps" view for the "Where" page? I can show you how to embed a simple map so users can see where the courses are located.
