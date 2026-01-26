Here is how to build the "Who" (Player Buddy List) page.
This requires a slightly different design than the "Match Cards." We want a list of people, likely with profile pictures (avatars), names, and their golf handicap.
Step 1: Update main.go (Backend)
We need to define what a "Player" looks like and add an API route for it.
Add this code to main.go:
// 1. Define the Player Structure
type Player struct {
    ID       string
    Name     string
    Handicap string // e.g., "12.5" or "Scratch"
    Location string
    Status   string // e.g., "Online", "On Course"
    Avatar   string // URL to image or initials
}

// 2. API Handler for Players
func apiPlayersHandler(w http.ResponseWriter, r *http.Request) {
    // Mock Data
    players := []Player{
        {ID: "1", Name: "Kyle2501", Handicap: "8.2", Location: "Phoenix, AZ", Status: "Online", Avatar: "K"},
        {ID: "2", Name: "Sarah_Golfs", Handicap: "14.5", Location: "Scottsdale, AZ", Status: "On Course", Avatar: "S"},
        {ID: "3", Name: "MikePro", Handicap: "+1.2", Location: "Mesa, AZ", Status: "Offline", Avatar: "M"},
        {ID: "4", Name: "NewbieJoe", Handicap: "28.0", Location: "Tempe, AZ", Status: "Online", Avatar: "N"},
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(players)
}

// ... Inside func main() ...
// http.HandleFunc("/api/players", apiPlayersHandler)

Step 2: Update HTML/CSS (Frontend)
Since this is a list of people, we don't want giant cards. We want compact rows.
Add this CSS to your <style> section in layout_main_page.html:
/* --- Player List Styling --- */
.player-card {
    display: flex;
    align-items: center;
    background: white;
    padding: 15px;
    border-radius: 12px;
    margin-bottom: 12px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.05);
}

/* Circular Avatar */
.avatar {
    width: 50px;
    height: 50px;
    background-color: #2c3e50;
    color: white;
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    font-weight: bold;
    font-size: 1.2rem;
    margin-right: 15px;
}

/* Player Info */
.player-info {
    flex-grow: 1; /* Takes up remaining space */
}

.player-name {
    font-weight: bold;
    font-size: 1rem;
    color: #2c3e50;
    margin: 0;
}

.player-details {
    font-size: 0.85rem;
    color: #7f8c8d;
}

/* Handicap Pill */
.handicap-tag {
    background-color: #f1c40f; /* Yellow */
    color: #333;
    font-weight: bold;
    font-size: 0.8rem;
    padding: 4px 8px;
    border-radius: 12px;
}

Step 3: JavaScript for the "Who" Page
You can replace your previous loadMatches script with this one (or create a button to toggle between them). This script fetches from /api/players and renders the player list.
async function loadPlayers() {
    try {
        const response = await fetch('/api/players');
        const players = await response.json();
        const container = document.getElementById('match-container'); // Re-using the same container

        container.innerHTML = '<h2>Player Directory</h2>';

        players.forEach(player => {
            const playerHTML = `
                <div class="player-card">
                    <div class="avatar">${player.Avatar}</div>
                    
                    <div class="player-info">
                        <div class="player-name">${player.Name}</div>
                        <div class="player-details">📍 ${player.Location} • ${player.Status}</div>
                    </div>

                    <div class="handicap-tag">HCP: ${player.Handicap}</div>
                </div>
            `;
            container.innerHTML += playerHTML;
        });

    } catch (error) {
        console.error('Error loading players:', error);
    }
}

How to Toggle Between Views?
To make your app feel real, you can add buttons to the top of your HTML to switch between the "Matches" feed and the "Players" list without reloading the page.
Would you like me to show you how to add a bottom navigation bar (like Instagram) to switch between these views?
