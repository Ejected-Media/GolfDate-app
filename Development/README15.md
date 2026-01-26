Great! Splitting your code makes it much easier to manage as your project grows.
We will reorganize your project into three files instead of one.
 * models.go: Holds your data structures (The "Blueprints").
 * handlers.go: Holds the logic for your pages and APIs (The "Brain").
 * main.go: Starts the server and connects the routes (The "Engine").
Since they will all belong to package main, they can "see" each other automatically without complex imports.
1. Create models.go
Create a new file named models.go and paste all your struct definitions here.
package main

// --- DATA STRUCTURES ---

// For the HTML Page
type GolfPageData struct {
    PageTitle string
    PagePath  string
    SOSNav    []navList
    Matches   []Match
}

type navList struct {
    PageTitle string
    PageID    string
}

// For the Match Feed
type Match struct {
    Type     string
    Host     string
    Date     string
    Location string
    Cost     string
    Theme    string
    Why      string
}

// For the Player Directory
type Player struct {
    ID       string
    Name     string
    Handicap string
    Location string
    Status   string
    Avatar   string
}

// For the User Profile
type UserProfile struct {
    Name       string
    Handicap   string
    HomeCourse string
    Status     string
}

2. Create handlers.go
Create a new file named handlers.go. Move all your func ...Handler logic here.
package main

import (
    "encoding/json"
    "net/http"
    "text/template"
)

// --- "MOCK" DATABASE VARIABLES ---
// (In a real app, these would come from a DB connection)

var currentUser = UserProfile{
    Name:       "Kyle2501",
    Handicap:   "12.4",
    HomeCourse: "Pebble Creek",
    Status:     "Online",
}

var myMatches = []Match{
    {Type: "Casual Scramble", Host: "Mike & Sarah", Date: "Sat, Oct 24 @ 9:00 AM", Location: "Pebble Creek GC", Cost: "$45.00", Theme: "header-scramble", Why: "Networking"},
    {Type: "Competitive Skins", Host: "Kyle2501", Date: "Sun, Oct 25 @ 7:30 AM", Location: "Troon North", Cost: "$120.00", Theme: "header-competitive", Why: "Serious Play"},
    {Type: "Range & 9 Holes", Host: "New Golfer Group", Date: "Tue, Oct 27 @ 4:00 PM", Location: "TopGolf", Cost: "$25.00", Theme: "header-practice", Why: "Practice"},
}

var myPlayers = []Player{
    {ID: "1", Name: "Kyle2501", Handicap: "8.2", Location: "Phoenix, AZ", Status: "Online", Avatar: "K"},
    {ID: "2", Name: "Sarah_Golfs", Handicap: "14.5", Location: "Scottsdale, AZ", Status: "On Course", Avatar: "S"},
}

// --- HANDLERS ---

// 1. HTML Page Handler
func indexHandler(w http.ResponseWriter, r *http.Request) {
    // Basic route check logic can stay here or be simplified
    pageData := GolfPageData{
        PageTitle: "GolfDate App",
        PagePath:  r.URL.Path,
        Matches:   myMatches, 
    }

    t, err := template.ParseFiles("layout_main_page.html")
    if err != nil {
        http.Error(w, "Could not load template", 500)
        return
    }
    t.Execute(w, pageData)
}

// 2. API: Get Matches
func apiMatchesHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(myMatches)
}

// 3. API: Get Players
func apiPlayersHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(myPlayers)
}

// 4. API: Get/Update Profile
func apiProfileHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")

    if r.Method == "GET" {
        json.NewEncoder(w).Encode(currentUser)
        return
    }

    if r.Method == "POST" {
        var newProfile UserProfile
        if err := json.NewDecoder(r.Body).Decode(&newProfile); err != nil {
            http.Error(w, err.Error(), 400)
            return
        }
        currentUser = newProfile
        json.NewEncoder(w).Encode(currentUser)
    }
}

3. Update main.go
Now, delete almost everything in main.go so it looks clean like this. It simply acts as the "Traffic Controller."
package main

import (
    "log"
    "net/http"
    "os"
)

func main() {
    appName := "GolfDate App v1.0"
    
    // --- ROUTER SETUP ---
    
    // Serve the Main HTML Page (Catch-all)
    http.HandleFunc("/", indexHandler)
    
    // Serve APIs
    http.HandleFunc("/api/matches", apiMatchesHandler)
    http.HandleFunc("/api/players", apiPlayersHandler)
    http.HandleFunc("/api/profile", apiProfileHandler)

    // --- SERVER STARTUP ---
    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }

    log.Printf("Starting %s...", appName)
    log.Printf("Server active at http://localhost:%s", port)

    if err := http.ListenAndServe(":"+port, nil); err != nil {
        log.Fatal("Error Starting Server:", err)
    }
}

How to Run It Now
Because you split the code into multiple files, you cannot just run go run main.go anymore (Go won't know where the other files are).
Instead, run this command in your terminal:
go run .

(The . tells Go to "compile all files in the current folder together".)
Next Step:
Now that your code is clean and modular, would you like to connect a real database (like SQLite) so that your data (matches and profile) actually saves to a file and doesn't disappear when you restart the server?
