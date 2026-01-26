Here is your updated handlers.go.
I have updated the indexHandler so it now populates the CurrentUser field we just added to your models. This means your HTML templates can now access {{ .CurrentUser.Username }} to show things like "Welcome back, Kyle!"
Updated handlers.go
package main

import (
    "encoding/json"
    "net/http"
    "text/template"
)

// --- MOCK DATA ---
// (We keep this mock data here until we connect a real database)

// 1. The User currently using the app
var loggedInUser = AuthenticatedUser{
    IsLoggedIn: true,
    Username:   "Kyle2501",
    Avatar:     "K", // In a real app, this would be a URL to an image
}

// 2. Matches
var myMatches = []Match{
    {Type: "Casual Scramble", Host: "Mike & Sarah", Date: "Sat, Oct 24 @ 9:00 AM", Location: "Pebble Creek GC", Cost: "$45.00", Theme: "header-scramble", Why: "Networking"},
    {Type: "Competitive Skins", Host: "Kyle2501", Date: "Sun, Oct 25 @ 7:30 AM", Location: "Troon North", Cost: "$120.00", Theme: "header-competitive", Why: "Serious Play"},
}

// 3. Players Directory
var myPlayers = []UserProfile{
    {ID: "1", Name: "Kyle2501", Handicap: "8.2", HomeCourse: "Troon North", Status: "Online", Avatar: "K"},
    {ID: "2", Name: "Sarah_Golfs", Handicap: "14.5", HomeCourse: "Pebble Creek", Status: "On Course", Avatar: "S"},
}

// --- HANDLERS ---

// 1. HTML Page Handler (The "Traffic Controller")
func indexHandler(w http.ResponseWriter, r *http.Request) {
    
    // Prepare the data container
    pageData := GolfPageData{
        PageTitle:   "GolfDate App",
        PagePath:    r.URL.Path,
        CurrentUser: loggedInUser, // <--- NOW PASSING USER DATA
        Matches:     myMatches,    // Default data for the feed
    }

    // Logic: If we are on specific pages, we might want to change the title
    if r.URL.Path == "/profile" {
        pageData.PageTitle = "My Profile"
    }

    // Load the HTML file
    t, err := template.ParseFiles("layout_main_page.html")
    if err != nil {
        http.Error(w, "Could not load template", 500)
        return
    }
    t.Execute(w, pageData)
}

// 2. API: Get Matches (JSON)
func apiMatchesHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(myMatches)
}

// 3. API: Get Players (JSON)
func apiPlayersHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(myPlayers)
}

// 4. API: Get/Update Profile (JSON)
func apiProfileHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")

    // GET: Send the current user profile
    if r.Method == "GET" {
        // We convert AuthenticatedUser to UserProfile for editing
        profile := UserProfile{
            Name:       loggedInUser.Username,
            Handicap:   "8.2", // Mock value
            HomeCourse: "Troon North",
            Status:     "Online",
        }
        json.NewEncoder(w).Encode(profile)
        return
    }

    // POST: Save updates
    if r.Method == "POST" {
        var newProfile UserProfile
        if err := json.NewDecoder(r.Body).Decode(&newProfile); err != nil {
            http.Error(w, err.Error(), 400)
            return
        }
        
        // Update the mock variable
        loggedInUser.Username = newProfile.Name
        // (In a real app, you would save Handicap/Course to DB here)
        
        json.NewEncoder(w).Encode(newProfile)
    }
}

How to use this in your HTML
Now that indexHandler is passing .CurrentUser, you can update your Top Bar in layout_main_page.html to be dynamic.
Change this:
<div class="top_bar">
    GolfDate ⛳
</div>

To this:
<div class="top_bar">
    <span>GolfDate ⛳</span>
    {{ if .CurrentUser.IsLoggedIn }}
        <span style="font-size: 0.9rem;">Hi, {{ .CurrentUser.Username }}!</span>
    {{ else }}
        <span>Login</span>
    {{ end }}
</div>

Next Step:
Now that your backend is solid, do you want to add the "Tee Time" scheduler (using a simple Calendar interface) so users can actually create a match?
