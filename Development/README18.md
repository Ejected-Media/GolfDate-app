This is a great feature to add. A "Scheduler" allows users to move from passive browsing to active hosting.
To keep it mobile-friendly, we will use a Floating Action Button (+) that opens a "New Match" Modal.
Step 1: Update handlers.go (Backend)
We need an API endpoint that accepts a POST request with the new match details and adds it to our list.
Add this function to handlers.go:
// 5. API: Create a New Match
func apiCreateMatchHandler(w http.ResponseWriter, r *http.Request) {
    if r.Method != "POST" {
        http.Error(w, "Method not allowed", 405)
        return
    }

    var newMatch Match
    // Decode the JSON sent from the app
    err := json.NewDecoder(r.Body).Decode(&newMatch)
    if err != nil {
        http.Error(w, err.Error(), 400)
        return
    }

    // Set some defaults if missing
    if newMatch.Host == "" {
        newMatch.Host = loggedInUser.Username // The current user is the host
    }
    
    // Assign a theme color based on type (Logic to make it look nice)
    if newMatch.Type == "Casual" {
        newMatch.Theme = "header-scramble"
    } else if newMatch.Type == "Competitive" {
        newMatch.Theme = "header-competitive"
    } else {
        newMatch.Theme = "header-practice"
    }

    // Add to our "Database"
    // (Note: append puts it at the end. To put it at the top, we might want to reverse sort later)
    myMatches = append([]Match{newMatch}, myMatches...) // Prepend (add to top)

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(newMatch)
}

Don't forget to register this in main.go: http.HandleFunc("/api/matches/create", apiCreateMatchHandler)
Step 2: Update HTML/CSS (The UI)
We need a "+" button and a popup form.
A. The CSS (Add to <style>)
/* --- Floating Action Button (FAB) --- */
.fab-btn {
    position: fixed;
    bottom: 80px; /* Above the bottom nav */
    right: 20px;
    background-color: #27ae60;
    color: white;
    width: 60px;
    height: 60px;
    border-radius: 50%;
    border: none;
    box-shadow: 0 4px 15px rgba(39, 174, 96, 0.4);
    font-size: 2rem;
    display: flex;
    justify-content: center;
    align-items: center;
    cursor: pointer;
    z-index: 1000;
    transition: transform 0.2s;
}
.fab-btn:active { transform: scale(0.9); }

/* --- The Modal Overlay --- */
.modal-overlay {
    display: none; /* Hidden by default */
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    background: rgba(0,0,0,0.5); /* Dimmed background */
    z-index: 2000;
    justify-content: center;
    align-items: center;
}

.modal-content {
    background: white;
    width: 90%;
    max-width: 400px;
    border-radius: 16px;
    padding: 20px;
    box-shadow: 0 10px 25px rgba(0,0,0,0.2);
    animation: slideUp 0.3s ease;
}

@keyframes slideUp {
    from { transform: translateY(50px); opacity: 0; }
    to { transform: translateY(0); opacity: 1; }
}

B. The HTML (Add inside <body>, e.g., before <script>)
<button class="fab-btn" onclick="openModal()">+</button>

<div id="create-modal" class="modal-overlay">
    <div class="modal-content">
        <h2 style="margin-top:0;">Schedule Tee Time</h2>
        
        <div class="form-group">
            <label class="form-label">MATCH TYPE</label>
            <select id="new-type" class="form-input" style="background:white;">
                <option value="Casual">Casual Round</option>
                <option value="Competitive">Competitive / Money Game</option>
                <option value="Practice">Range / Practice</option>
            </select>
        </div>

        <div class="form-group">
            <label class="form-label">DATE & TIME</label>
            <input type="datetime-local" id="new-date" class="form-input">
        </div>

        <div class="form-group">
            <label class="form-label">COURSE</label>
            <input type="text" id="new-location" class="form-input" placeholder="e.g. Troon North">
        </div>

        <div class="form-group">
            <label class="form-label">COST (Approx)</label>
            <input type="text" id="new-cost" class="form-input" placeholder="e.g. $50">
        </div>

        <div class="form-group">
            <label class="form-label">NOTES</label>
            <input type="text" id="new-why" class="form-input" placeholder="e.g. Skins game, $5 a hole">
        </div>

        <div style="display:flex; gap:10px; margin-top:20px;">
            <button class="btn-join" style="background:#e74c3c;" onclick="closeModal()">Cancel</button>
            <button class="btn-join" onclick="submitMatch()">Create Match</button>
        </div>
    </div>
</div>

Step 3: Update JavaScript (The Logic)
Add these functions to your script. This handles opening the modal, gathering the data, and sending it to Go.
// --- Modal Logic ---
function openModal() {
    document.getElementById('create-modal').style.display = 'flex';
}

function closeModal() {
    document.getElementById('create-modal').style.display = 'none';
}

// --- Submit Logic ---
async function submitMatch() {
    // 1. Gather Data
    const type = document.getElementById('new-type').value;
    const dateRaw = document.getElementById('new-date').value; // Returns "2023-10-24T09:00"
    const location = document.getElementById('new-location').value;
    const cost = document.getElementById('new-cost').value;
    const why = document.getElementById('new-why').value;

    // Format Date slightly better (optional cleanup)
    const dateObj = new Date(dateRaw);
    const dateFormatted = dateObj.toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric' }) + 
                          " @ " + dateObj.toLocaleTimeString('en-US', { hour: 'numeric', minute: '2-digit' });

    const newMatchData = {
        Type: type,
        Date: dateFormatted,
        Location: location,
        Cost: cost,
        Why: why
    };

    try {
        // 2. Send to Go Server
        const response = await fetch('/api/matches/create', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(newMatchData)
        });

        if (response.ok) {
            // 3. Success! Close modal and refresh feed
            closeModal();
            alert("Match Created!");
            switchTab('matches', document.querySelectorAll('.nav-item')[0]); // Force switch to feed
            loadMatches(); // Reload the list to show the new one
        } else {
            alert("Error creating match.");
        }
    } catch (e) {
        console.error(e);
        alert("Server error.");
    }
}

How to Test
 * Restart your server (go run .).
 * Click the big green + button.
 * Fill out the form (e.g., "Casual", "Troon North", "$100").
 * Click Create Match.
 * The modal will close, and your new match will instantly appear at the top of the "Matches" feed!
 * 
