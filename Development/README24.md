That is a fantastic product feature idea.
Exporting a "Stylized Notion Page" as a Match Recap aligns perfectly with modern "Life OS" workflows. Instead of just a fleeting notification, your users get a permanent, beautiful artifact of their game that they can duplicate into their own workspaces.
Here is how we design the "Notion Recap Engine" into your architecture.
The Concept: "Match Recap Cards"
When a match is marked "Complete," your Go server will automatically talk to the Notion API to generate a new page.
The Output: A stylized page containing:
 * Cover Image: The Golf Course (fetched from Google/Leaflet data).
 * Icon: ⛳ or the winner's avatar.
 * Properties: Date, Course Name, Total Score, Winner.
 * Body: A clean table of the scorecard and a "Memories" section for photos.
1. The Data Flow
We need to add a connection from your Go Backend to the Notion API.
 * Trigger: User clicks "Finalize Match" in the App.
 * Processing: Go Server calculates the winner and formats the data.
 * Generation: Go Server sends a JSON payload to Notion.
 * Delivery: Notion returns a URL (e.g., notion.so/Match-Recap-Troon...).
 * Notification: The App (and Discord Bot) shares this link with the players.
2. Update models.go (Adding Scores)
To make the recap useful, we need to track scores inside the match.
// Update your Match struct to include a scorecard
type Match struct {
    // ... existing fields ...
    IsComplete bool
    Scores     map[string]int // Map of "Username" -> "Score" (e.g. "Kyle2501": 72)
    NotionURL  string         // The link to the generated page
}

3. The Notion Generator (notion_service.go)
Create a new file notion_service.go. This is a dedicated "Service" for talking to Notion.
Note: You will need an "Internal Integration Token" from Notion Developers.
package main

import (
    "bytes"
    "encoding/json"
    "fmt"
    "net/http"
)

const (
    NOTION_API_URL = "https://api.notion.com/v1/pages"
    NOTION_VERSION = "2022-06-28"
    DATABASE_ID    = "YOUR_NOTION_DATABASE_ID" // The parent page/db where these live
    NOTION_TOKEN   = "YOUR_SECRET_TOKEN"
)

// Helper to create the page
func createNotionRecap(match Match) (string, error) {
    
    // 1. Construct the Payload (The "Stylized" design)
    // Notion API is verbose. We build the JSON structure here.
    payload := map[string]interface{}{
        "parent": map[string]string{"database_id": DATABASE_ID},
        "icon":   map[string]string{"type": "emoji", "emoji": "⛳"},
        "cover":  map[string]map[string]string{
            "type": "external",
            "external": map[string]string{"url": "https://example.com/golf-course-image.jpg"}, // Dynamic Course Image
        },
        "properties": map[string]interface{}{
            "Match Name": map[string]interface{}{
                "title": []map[string]map[string]string{
                    {"text": {"content": match.Type + " @ " + match.Location}},
                },
            },
            "Date": map[string]interface{}{
                "date": map[string]string{"start": match.Date}, // Needs ISO 8601 format
            },
            "Cost": map[string]interface{}{
                "rich_text": []map[string]map[string]string{
                    {"text": {"content": match.Cost}},
                },
            },
        },
        // The Body Content (The Scorecard)
        "children": []map[string]interface{}{
            {
                "object": "block",
                "type":   "heading_2",
                "heading_2": map[string]interface{}{
                    "rich_text": []map[string]map[string]string{
                        {"text": {"content": "🏆 Final Scorecard"}},
                    },
                },
            },
            {
                "object": "block",
                "type":   "paragraph",
                "paragraph": map[string]interface{}{
                    "rich_text": []map[string]map[string]string{
                        {"text": {"content": "Kyle2501: 78 | Mike: 82 | Sarah: 79"}}, // Dynamic string
                    },
                },
            },
        },
    }

    // 2. Serialize and Send
    jsonData, _ := json.Marshal(payload)
    req, _ := http.NewRequest("POST", NOTION_API_URL, bytes.NewBuffer(jsonData))
    
    req.Header.Set("Authorization", "Bearer "+NOTION_TOKEN)
    req.Header.Set("Content-Type", "application/json")
    req.Header.Set("Notion-Version", NOTION_VERSION)

    client := &http.Client{}
    resp, err := client.Do(req)
    if err != nil {
        return "", err
    }
    defer resp.Body.Close()

    // 3. Parse Response to get the URL
    var result map[string]interface{}
    json.NewDecoder(resp.Body).Decode(&result)
    
    if url, ok := result["url"].(string); ok {
        return url, nil
    }

    return "", fmt.Errorf("failed to get URL")
}

4. How Users Experience This
 * The Game Ends: You (the host) open the app and enter the scores.
 * The Trigger: You tap "Finalize & Export".
 * The Result: * The Discord Bot pings the channel: "Match Complete! View the Recap here: [Notion Link]"
   * The link opens a beautiful Notion page.
   * Since it's Notion, users can comment on specific shots ("Remember that birdie on 12?"), upload their own photos to the page, or save it to their personal dashboard.
Why this is a "Killer Feature" for Groups
For a "multi-location organization," this creates a Knowledge Base of your history.
 * Year-End Reviews: You can easily filter the Notion Database to see "All Matches in 2025" or "All Wins by Kyle".
 * Rich Media: Notion handles photos/videos better than a simple database row. The page becomes a scrapbook.
Would you like to design the Database Schema next? Since we are now talking about storing scores, history, and Notion links, we probably need to move past the "Mock Data" variables and define real SQL tables.
