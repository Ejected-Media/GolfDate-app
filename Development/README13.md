Here is how to replace the boring blue pins with Custom Golf Flag Markers.
We will use a "Div Icon" in Leaflet, which allows us to draw the flag using simple HTML/CSS or an SVG. This keeps it fast and means you don't need to download any image files.
1. Update the loadMap Function
Replace your previous loadMap function with this updated version. I have added the golfFlagIcon definition at the start.
function loadMap() {
    const container = document.getElementById('match-container');
    
    // 1. Map Container
    container.innerHTML = `
        <style>
            .artistic-map .leaflet-tile-pane { filter: sepia(30%) contrast(95%); }
            
            /* CSS for the Marker Label (Tooltip) */
            .course-label {
                background: white;
                border: 1px solid #27ae60;
                color: #2c3e50;
                font-weight: bold;
                padding: 2px 6px;
                border-radius: 4px;
                white-space: nowrap;
                box-shadow: 0 2px 4px rgba(0,0,0,0.2);
            }
        </style>
        <div id="map" class="artistic-map" style="width: 100%; height: 65vh; border-radius: 12px; z-index: 1;"></div>
    `;

    const map = L.map('map').setView([33.4484, -112.0740], 10);

    L.tileLayer('https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png', {
        attribution: '&copy; OSM & Carto',
        maxZoom: 20
    }).addTo(map);

    // --- 2. CREATE THE CUSTOM GOLF FLAG ICON ---
    const golfFlagIcon = L.divIcon({
        className: 'custom-div-icon',
        html: `
            <div style="position:relative; top:-30px; left:-5px;">
                <div style="width: 2px; height: 30px; background: #333; position: absolute; left: 0; bottom: 0;"></div>
                <div style="width: 0; height: 0; 
                            border-top: 10px solid transparent;
                            border-bottom: 10px solid transparent;
                            border-left: 15px solid #c0392b; /* Red Flag */
                            position: absolute; left: 2px; top: 0;">
                </div>
                <div style="width: 10px; height: 4px; background: rgba(0,0,0,0.3); border-radius: 50%; position: absolute; bottom: -2px; left: -4px;"></div>
            </div>
        `,
        iconSize: [30, 42],
        iconAnchor: [5, 42] // The "tip" of the pole touches the map location
    });

    // --- 3. ADD COURSES WITH THE FLAG ---
    const courses = [
        { name: "Pebble Creek", lat: 33.47, lng: -112.39 },
        { name: "Troon North", lat: 33.72, lng: -111.85 },
        { name: "TopGolf", lat: 33.45, lng: -111.90 },
        { name: "Phoenician", lat: 33.51, lng: -111.95 }
    ];

    courses.forEach(course => {
        L.marker([course.lat, course.lng], { icon: golfFlagIcon }) // <--- Apply the icon here
            .addTo(map)
            .bindTooltip(course.name, { // Adds a hover label
                permanent: false, 
                direction: 'top',
                className: 'course-label',
                offset: [0, -40]
            })
            .bindPopup(`<b>${course.name}</b><br><button onclick="alert('Booking ${course.name}!')">Book Tee Time</button>`);
    });
}

What this does:
 * Draws a Flag: Instead of an image, it draws a red flag and a pole using CSS borders and divs. This means it renders instantly and looks sharp on any screen.
 * Anchoring: The line iconAnchor: [5, 42] ensures that the bottom of the pole sits exactly on the GPS coordinate, not floating in the air.
 * Tooltips: I added .bindTooltip. When you hover (or tap near) the flag, the name of the course pops up in a nice white box.
Next Steps
Your app now has:
 * A Match Feed (Cards).
 * A Player Directory (List).
 * An Artistic Map (Golf Flags).
Would you like to tackle the "Profile" page next? We can make a simple form where the user can set their Handicap and Home Course.
