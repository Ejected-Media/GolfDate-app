Here is how to add a JSON API to your Go server.
This is crucial for mobile apps. When your future iPhone/Android app runs, it won't load the HTML page; it will hit this API URL to get just the raw data (the matches) so it can display them natively.
1. Add the API Handler to main.go
Add this function anywhere in your main.go file (e.g., above func main).
import (
    "encoding/json" // <--- Make sure to add this to your imports at the top!
    // ... other imports like "net/http"
)

// API Handler: Returns match data as JSON instead of HTML
func apiMatchesHandler(w http.ResponseWriter, r *http.Request) {
    
    // 1. Create the data (In real life, fetch this from DB)
    myMatches := []Match{
        {
            Type: "Casual Scramble", Host: "Mike & Sarah", Date: "Sat, Oct 24 @ 9:00 AM",
            Location: "Pebble Creek GC", Cost: "$45.00", Theme: "header-scramble", Why: "Networking",
        },
        {
            Type: "Competitive Skins", Host: "Kyle2501", Date: "Sun, Oct 25 @ 7:30 AM",
            Location: "Troon North", Cost: "$120.00", Theme: "header-competitive", Why: "Serious Play",
        },
        {
            Type: "Range & 9 Holes", Host: "New Golfer Group", Date: "Tue, Oct 27 @ 4:00 PM",
            Location: "TopGolf", Cost: "$25.00", Theme: "header-practice", Why: "Practice",
        },
    }

    // 2. Set Header so the browser/app knows it's JSON
    w.Header().Set("Content-Type", "application/json")

    // 3. Convert Struct to JSON and send it
    json.NewEncoder(w).Encode(myMatches)
}

2. Register the Route in func main()
Inside your func main(), add this line along with your other http.HandleFunc calls.
func main() {
    // ... existing code ...

    // The Standard Web Page
    http.HandleFunc("/", indexHandler)

    // NEW: The API Endpoint (for mobile apps or JS)
    http.HandleFunc("/api/matches", apiMatchesHandler)

    // ... rest of your code ...
}

3. How to Test It
 * Run your server: go run main.go
 * Open your browser to: http://localhost:8080/api/matches
What you will see:
Instead of a pretty website, you will see raw data text like this. This is exactly what a mobile app wants to read:
[
  {"Type":"Casual Scramble", "Host":"Mike & Sarah", "Cost":"$45.00", ...},
  {"Type":"Competitive Skins", "Host":"Kyle2501", "Cost":"$120.00", ...}
]

Would you like me to write a small JavaScript snippet that you can put in your HTML to fetch this data and update the page without reloading (AJAX)?
