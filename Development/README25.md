This is the "Architecture Blueprint" for your data. Moving from mock variables (Go structs) to a real database (SQL) is what turns a prototype into a production app.
Since you are targeting a multi-location organization that needs history tracking and Notion integration, we need a relational schema.
The Database Schema
We will use 5 Core Tables. This structure is normalized (clean separation of data) but flexible enough for your needs.
1. Users (The Golfers)
Stores identity and basic stats.
 * id (Primary Key)
 * username
 * email
 * handicap (Float)
 * home_course_id (Foreign Key)
 * discord_id (For linking the bot later)
 * avatar_url
2. Courses (The Map Data)
Stores the static info about locations.
 * id (PK)
 * name
 * address
 * geo_lat / geo_lng
 * par (Total par, usually 72)
 * website_url
3. Matches (The Events)
Stores the "Header" info for a game.
 * id (PK)
 * host_id (FK -> Users)
 * course_id (FK -> Courses)
 * date_scheduled (DateTime)
 * status (Enum: 'Open', 'Active', 'Complete', 'Canceled')
 * match_type (String: 'Scramble', 'Skins', etc.)
 * notion_page_url (String: The link to the recap)
4. Match_Participants (The Roster)
A "Join Table" that links Users to Matches. This handles the many-to-many relationship (one match has many players; one player has many matches).
 * match_id (FK)
 * user_id (FK)
 * role (Enum: 'Host', 'Player', 'Substitute')
 * rsvp_status (Enum: 'Going', 'Maybe', 'Declined')
5. Scores (The Results)
Stores the final data.
 * id (PK)
 * match_id (FK)
 * user_id (FK)
 * gross_score (Int: e.g., 82)
 * net_score (Int: e.g., 70)
 * notes (String: "Eagle on 14")
SQL Implementation (The Code)
You can save this as schema.sql. This file can be used to initialize SQLite (for mobile/dev) or PostgreSQL (for production).
-- 1. USERS
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) UNIQUE,
    handicap DECIMAL(4, 1) DEFAULT 0.0,
    discord_id VARCHAR(50),
    avatar_url TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 2. COURSES
CREATE TABLE courses (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    address TEXT,
    geo_lat DECIMAL(10, 8),
    geo_lng DECIMAL(11, 8),
    par INT DEFAULT 72,
    image_url TEXT
);

-- 3. MATCHES
CREATE TABLE matches (
    id SERIAL PRIMARY KEY,
    host_id INT REFERENCES users(id),
    course_id INT REFERENCES courses(id),
    match_type VARCHAR(50), -- 'Scramble', 'Stroke Play'
    scheduled_at TIMESTAMP NOT NULL,
    status VARCHAR(20) DEFAULT 'Open', -- 'Open', 'Complete'
    cost_estimate VARCHAR(50),
    notion_url TEXT, -- Link to the stylized recap
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 4. PARTICIPANTS (Who is playing?)
CREATE TABLE match_participants (
    match_id INT REFERENCES matches(id) ON DELETE CASCADE,
    user_id INT REFERENCES users(id) ON DELETE CASCADE,
    rsvp_status VARCHAR(20) DEFAULT 'Pending', -- 'Going', 'Declined'
    PRIMARY KEY (match_id, user_id)
);

-- 5. SCORES (Final results)
CREATE TABLE scores (
    id SERIAL PRIMARY KEY,
    match_id INT REFERENCES matches(id),
    user_id INT REFERENCES users(id),
    gross_score INT,
    net_score INT,
    notes TEXT
);

How this enables your "Multi-Location" Strategy
 * Scalable History: Because you have a scores table separate from matches, you can run powerful queries later like: "Who has the lowest average score at Troon North?" or "Show me all matches played in Phoenix vs. Seattle."
 * Flexible Rosters: The match_participants table allows you to have 2 players or 20 players in a match without changing the database structure.
 * Notion Ready: The notion_url column in the matches table is the bridge between your structured data (SQL) and your stylized "Life OS" (Notion).
Next Step Recommendation
You now have a complete theoretical architecture:
 * Code: Go + Python Sidecar
 * UI: Mobile Web + Discord
 * Data: SQL Schema + Notion Recaps
Would you like to wrap this up by creating a "Development Checklist" (a step-by-step to-do list) that you can paste into your Notion or GitHub Issues to track your progress building this out?
