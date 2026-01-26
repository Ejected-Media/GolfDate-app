This is great. You have a solid Go server structure. To get the Card Feed working, we need to do three specific things:
 * Define a Match struct in Go to hold the data (Date, Price, Location, etc.).
 * Add the Match data to your GolfPageData.
 * Update the HTML to loop through that data using Go templates ({{ range }}).
Here is the exact code to fix your main.go and your HTML.
Step 1: Update main.go
You need to add a Match struct and update GolfPageData. I also fixed a bug in your indexHandler (the if r.URL.Path != "/" block was breaking your other pages like /who or /what).
Replace your types and indexHandler with this:
// ... imports ...

// 1. NEW: Define what a "Match" looks like
type Match struct {
    Type     string // e.g., "Casual Scramble"
    Host     string // e.g., "Mike & Sarah"
    Date     string // e.g., "Sat, Oct 24 @ 9:00 AM"
    Location string
    Cost     string
    Theme    string // CSS class: "header-scramble", "header-competitive"
    Why      string
}

type navList struct {
    pageTitle string
    pageID    string
}

// 2. UPDATE: Add a list of Matches to your Page Data
type GolfPageData struct {
    PageTitle string
    PagePath  string
    SOSNav    []navList
    Matches   []Match // <-- Added this
}

func indexHandler(w http.ResponseWriter, r *http.Request) {
    
    // BUG FIX: This check was blocking pages like /what or /who. 
    // Only check this if we are truly on the root path and not a sub-route.
    if r.URL.Path != "/" && r.URL.Path != "/what" && r.URL.Path != "/when" && r.URL.Path != "/who" && r.URL.Path != "/where" && r.URL.Path != "/why" && r.URL.Path != "/how" {
        // You might want to remove this strict check entirely if you are using specific handlers,
        // but for now, I commented it out so your other links work.
        // http.NotFound(w, r)
        // return
    }

    pageTitle := "www.GolfDate.me"
    pagePath := r.URL.Path

    // 3. CREATE DATA: Mock database of matches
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

    // Load data into the struct
    pageData := GolfPageData{
        PageTitle: pageTitle,
        PagePath:  pagePath,
        Matches:   myMatches, // <-- Injecting the data here
        SOSNav: []navList{
            {pageTitle: "one", pageID: "one"},
            {pageTitle: "two", pageID: "two"},
        },
    }

    // Dynamic Title Logic (Preserved from your code)
    if pagePath == "/what" { pageData.PageTitle = "What - Match Type" }
    if pagePath == "/where" { pageData.PageTitle = "Where - Location" }
    // ... add other ifs here ...

    // Execute Template
    t, err := template.ParseFiles("layout_main_page.html")
    if err != nil {
        http.Error(w, "Could not load template", 500)
        return
    }
    t.Execute(w, pageData)
}

Step 2: Update layout_main_page.html
Now, in your HTML file, replace the static "Card" section with this Go Loop. This tells Go: "For every match in the database, create one of these HTML cards."
Delete the old <div class="match-card">...</div> blocks and paste this inside <main>:
<main>

    {{ range .Matches }}
    <div class="match-card">
        <div class="card-header {{ .Theme }}">
            <h2 class="match-type">{{ .Type }}</h2>
            <div class="match-subtitle">Hosted by: {{ .Host }}</div>
        </div>

        <div class="card-body">
            <div class="info-row">
                <div class="label">📅 When</div>
                <div class="value">{{ .Date }}</div>
            </div>

            <div class="info-row">
                <div class="label">📍 Where</div>
                <div class="value">{{ .Location }}</div>
            </div>

            <div class="info-row">
                <div class="label">📝 Why</div>
                <div class="value">{{ .Why }}</div>
            </div>

            <div class="info-row">
                <div class="label">💰 Cost</div>
                <div class="value price-tag">{{ .Cost }}</div>
            </div>
        </div>

        <div class="card-actions">
            <button class="btn-join">Request to Join</button>
        </div>
    </div>
    {{ end }} </main>

Next Steps
 * Run go run main.go.
 * Go to http://localhost:8080/what (or any of your routes).
 * You will see the 3 cards generated automatically from the Go data!
Would you like me to create the JSON API handler? (This allows the mobile app to fetch this data without reloading the page).
