Here is how to build a fully functional User Profile Page where you can actually edit and save your details.
To do this, we need to add two things:
 * Backend (Go): A way to store and update your profile data.
 * Frontend (JS): A form to edit the data and a "Save" button.
Step 1: Update main.go (Backend)
We need to add a UserProfile struct and a variable to store it. We also need a new handler that can handle both GET (loading profile) and POST (saving profile).
Add this to main.go:
// 1. Define the Profile Structure
type UserProfile struct {
    Name       string
    Handicap   string
    HomeCourse string
    Status     string // e.g., "Looking for a game"
}

// 2. Create a "Mock Database" (Just a variable for now)
var currentUser = UserProfile{
    Name:       "Kyle2501",
    Handicap:   "12.4",
    HomeCourse: "Pebble Creek",
    Status:     "Online",
}

// 3. The API Handler
func apiProfileHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")

    // If the App asks for data (GET)
    if r.Method == "GET" {
        json.NewEncoder(w).Encode(currentUser)
        return
    }

    // If the App sends updates (POST)
    if r.Method == "POST" {
        var newProfile UserProfile
        // Read the data sent by the browser
        err := json.NewDecoder(r.Body).Decode(&newProfile)
        if err != nil {
            http.Error(w, err.Error(), 400)
            return
        }
        
        // Update our "Database"
        currentUser = newProfile
        
        // Send back the updated version
        json.NewEncoder(w).Encode(currentUser)
    }
}

// ... Remember to register this in func main() ...
// http.HandleFunc("/api/profile", apiProfileHandler)

Step 2: Add CSS for Forms
Add this to the <style> section of your HTML. This makes the inputs look like a modern mobile app (clean, spacious, rounded corners).
/* --- Profile Form Styling --- */
.profile-header {
    text-align: center;
    padding: 20px 0;
    background: white;
    border-radius: 12px;
    margin-bottom: 20px;
}

.profile-pic-large {
    width: 80px;
    height: 80px;
    background: #2c3e50;
    color: white;
    border-radius: 50%;
    margin: 0 auto 10px auto;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 2.5rem;
}

.form-group {
    background: white;
    padding: 15px;
    border-radius: 12px;
    margin-bottom: 15px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.05);
}

.form-label {
    display: block;
    color: #7f8c8d;
    font-size: 0.85rem;
    margin-bottom: 5px;
    font-weight: bold;
}

.form-input {
    width: 100%;
    border: none;
    font-size: 1.1rem;
    color: #2c3e50;
    font-weight: 500;
    outline: none;
    background: transparent;
    padding: 5px 0;
}

/* Valid/Invalid styling */
.form-input:focus {
    border-bottom: 2px solid #27ae60;
}

.btn-save {
    background-color: #27ae60; /* Green */
    color: white;
    border: none;
    padding: 15px;
    border-radius: 30px;
    font-size: 1.1rem;
    font-weight: bold;
    width: 100%;
    cursor: pointer;
    box-shadow: 0 4px 10px rgba(39, 174, 96, 0.3);
}

Step 3: Update loadProfile (JavaScript)
Replace your placeholder loadProfile function with this interactive version. It fetches the current data, puts it into input boxes, and handles the "Save" button click.
// --- Data Loader: PROFILE ---
async function loadProfile() {
    const container = document.getElementById('match-container');
    container.innerHTML = '<div style="text-align:center; padding:20px;">Loading Profile...</div>';

    try {
        // 1. Get current data from Go
        const response = await fetch('/api/profile');
        const user = await response.json();

        // 2. Render the Form
        container.innerHTML = `
            <div class="profile-header">
                <div class="profile-pic-large">${user.Name.charAt(0)}</div>
                <h2 style="margin:0;">${user.Name}</h2>
                <div style="color:#95a5a6; margin-top:5px;">Member since 2024</div>
            </div>

            <div class="form-group">
                <label class="form-label">DISPLAY NAME</label>
                <input type="text" id="input-name" class="form-input" value="${user.Name}">
            </div>

            <div class="form-group">
                <label class="form-label">GOLF HANDICAP</label>
                <input type="number" id="input-handicap" class="form-input" value="${user.Handicap}">
            </div>

            <div class="form-group">
                <label class="form-label">HOME COURSE</label>
                <input type="text" id="input-course" class="form-input" value="${user.HomeCourse}">
            </div>

            <div class="form-group">
                <label class="form-label">STATUS</label>
                <select id="input-status" class="form-input" style="background:white;">
                    <option value="Online" ${user.Status === 'Online' ? 'selected' : ''}>Online</option>
                    <option value="On Course" ${user.Status === 'On Course' ? 'selected' : ''}>On Course</option>
                    <option value="Busy" ${user.Status === 'Busy' ? 'selected' : ''}>Busy</option>
                </select>
            </div>

            <button class="btn-save" onclick="saveProfileData()">Save Changes</button>
            <div id="save-msg" style="text-align:center; color:#27ae60; margin-top:10px; opacity:0; transition:opacity 0.5s;">Saved Successfully!</div>
        `;

    } catch (e) {
        console.error(e);
        container.innerHTML = '<p>Error loading profile.</p>';
    }
}

// --- Action: SAVE PROFILE ---
async function saveProfileData() {
    const updatedUser = {
        Name: document.getElementById('input-name').value,
        Handicap: document.getElementById('input-handicap').value,
        HomeCourse: document.getElementById('input-course').value,
        Status: document.getElementById('input-status').value
    };

    try {
        // Send data to Go via POST
        const response = await fetch('/api/profile', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(updatedUser)
        });

        if (response.ok) {
            // Show "Saved" message
            const msg = document.getElementById('save-msg');
            msg.style.opacity = 1;
            setTimeout(() => { msg.style.opacity = 0; }, 2000);
            
            // Reload the name in the header immediately
            document.querySelector('.profile-header h2').innerText = updatedUser.Name;
            document.querySelector('.profile-pic-large').innerText = updatedUser.Name.charAt(0);
        }
    } catch (e) {
        alert("Failed to save.");
    }
}

How to Test It
 * Run go run main.go.
 * Open the app and click the Profile tab.
 * Change your Handicap to "5.0".
 * Click Save Changes.
 * Refresh the page. The handicap should still say "5.0" (because it's saved in the Go server's memory).
You now have a complete "CRUD" (Create, Read, Update) application loop!
Would you like me to help you tidy up the code by splitting the Go file? Right now main.go is getting quite large, and typically we would move the handlers to their own file.
