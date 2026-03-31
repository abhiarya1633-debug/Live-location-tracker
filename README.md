# Live-location-tracker
Tracking location of the family members to protect 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Live Location Tracker</title>
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <header>
            <h1>📍 Live Location Tracker</h1>
            <p>Share your location with friends & family (requires consent)</p>
        </header>

        <div class="controls">
            <button id="startTracking" class="btn-primary">Start Sharing Location</button>
            <button id="stopTracking" class="btn-secondary" style="display:none;">Stop Sharing</button>
            <input type="text" id="shareCode" placeholder="Enter share code to track" class="share-input">
            <button id="trackFriend" class="btn-primary">Track Friend</button>
        </div>

        <div id="map" style="height: 400px; width: 100%; margin: 20px 0;"></div>
        
        <div id="status" class="status"></div>
        <div id="shareLink" class="share-section" style="display:none;"></div>
    </div>

    <script src="script.js"></script>
</body>
</html>* { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: -apple-system, BlinkMacSystemFont, sans-serif; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); min-height: 100vh; }
.container { max-width: 800px; margin: 0 auto; padding: 20px; background: white; border-radius: 20px; box-shadow: 0 20px 40px rgba(0,0,0,0.1); margin-top: 20px; }

header { text-align: center; margin-bottom: 30px; color: #333; }
header h1 { font-size: 2.5em; margin-bottom: 10px; }
header p { color: #666; font-size: 1.1em; }

.controls { display: flex; gap: 10px; flex-wrap: wrap; justify-content: center; margin-bottom: 20px; }
.btn-primary, .btn-secondary { padding: 12px 24px; border: none; border-radius: 25px; font-size: 16px; cursor: pointer; transition: all 0.3s; }
.btn-primary { background: #4CAF50; color: white; }
.btn-primary:hover { background: #45a049; transform: translateY(-2px); }
.btn-secondary { background: #f44336; color: white; }
.btn-secondary:hover { background: #da190b; }
.share-input { padding: 12px; border: 2px solid #ddd; border-radius: 25px; font-size: 16px; width: 200px; }

#map { border-radius: 15px; box-shadow: 0 10px 30px rgba(0,0,0,0.2); }

.status { text-align: center; padding: 15px; background: #e8f5e8; border-radius: 10px; margin: 20px 0; font-weight: bold; }
.share-section { background: #e3f2fd; padding: 20px; border-radius: 15px; text-align: center; }
.share-section input { width: 300px; padding: 12px; border: 2px solid #2196F3; border-radius: 25px; font-size: 16px; margin-right: 10px; }
.share-section button { background: #2196F3; color: white; border: none; padding: 12px 24px; border-radius: 25px; cursor: pointer; }

@media (max-width: 600px) {
    .controls { flex-direction: column; align-items: center; }
    .share-input { width: 100%; max-width: 300px; }
}class LocationTracker {
    constructor() {
        this.map = null;
        this.userMarker = null;
        this.friendMarkers = new Map();
        this.watchId = null;
        this.shareCode = this.generateCode();
        this.initMap();
        this.bindEvents();
        this.updateStatus('Ready to share your location!');
    }

    initMap() {
        this.map = L.map('map').setView([40.7128, -74.0060], 10);
        L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
            attribution: '© OpenStreetMap contributors'
        }).addTo(this.map);
    }

    bindEvents() {
        document.getElementById('startTracking').onclick = () => this.startTracking();
        document.getElementById('stopTracking').onclick = () => this.stopTracking();
        document.getElementById('trackFriend').onclick = () => this.trackFriend();
    }

    generateCode() {
        return 'LOC' + Math.random().toString(36).substr(2, 6).toUpperCase();
    }

    async startTracking() {
        if (!navigator.geolocation) {
            this.updateStatus('Geolocation not supported');
            return;
        }

        // Show share code
        document.getElementById('shareLink').style.display = 'block';
        document.getElementById('shareLink').innerHTML = `
            <h3>Share this code: <strong>${this.shareCode}</strong></h3>
            <input type="text" value="${window.location.origin}/#${this.shareCode}" readonly>
            <button onclick="navigator.clipboard.writeText('${window.location.origin}/#${this.shareCode}')">Copy Link</button>
        `;

        this.watchId = navigator.geolocation.watchPosition(
            pos => this.updatePosition(pos),
            err => this.handleError(err),
            { enableHighAccuracy: true, timeout: 10000, maximumAge: 60000 }
        );

        document.getElementById('startTracking').style.display = 'none';
        document.getElementById('stopTracking').style.display = 'inline-block';
        this.updateStatus('Sharing location...');
    }

    stopTracking() {
        if (this.watchId) {
            navigator.geolocation.clearWatch(this.watchId);
            this.watchId = null;
        }
        if (this.userMarker) {
            this.map.removeLayer(this.userMarker);
            this.userMarker = null;
        }
        document.getElementById('stopTracking').style.display = 'none';
        document.getElementById('startTracking').style.display = 'inline-block';
        document.getElementById('shareLink').style.display = 'none';
        this.updateStatus('Location sharing stopped');
    }

    updatePosition(position) {
        const { latitude, longitude, accuracy } = position.coords;
        this.updateStatus(`Location updated (Accuracy: ${Math.round(accuracy)}m)`);

        if (this.userMarker) {
            this.userMarker.setLatLng([latitude, longitude]);
        } else {
            this.userMarker = L.marker([latitude, longitude], {
                icon: L.divIcon({
                    className: 'user-icon',
                    html: '<div style="background: #4CAF50; width: 20px; height: 20px; border-radius: 50%; border: 3px solid white; box-shadow: 0 2px 10px rgba(0,0,0,0.3);"></div>',
                    iconSize: [26, 26]
                })
            }).addTo(this.map).bindPopup('You are here');
        }

        this.map.setView([latitude, longitude], 15);

        // Simulate sending to server (in real app, use WebSocket/Fetch)
        console.log('Location update:', { latitude, longitude, shareCode: this.shareCode });
    }

    trackFriend() {
        const code = document.getElementById('shareCode').value.toUpperCase();
        if (code) {
            this.updateStatus(`Tracking friend with code: ${code}`);
            // In real app: fetch friend location from server
            this.simulateFriendLocation(code);
        }
    }

    simulateFriendLocation(code) {
        // Demo: random friend location
        const friendLat = 40.7128 + (Math.random() - 0.5) * 0.02;
        const friendLng = -74.0060 + (Math.random() - 0.5) * 0.02;
        
        const friendId = `friend_${code}`;
        if (this.friendMarkers.has(friendId)) {
            this.friendMarkers.get(friendId).setLatLng([friendLat, friendLng]);
        } else {
            const marker = L.marker([friendLat, friendLng], {
                icon: L.divIcon({
                    className: 'friend-icon',
                    html: '<div style="background: #2196F3; width: 18px; height: 18px; border-radius: 50%; border: 3px solid white;"></div>',
                    iconSize: [24, 24]
                })
            }).addTo(this.map).bindPopup(`Friend (${code})`);
            this.friendMarkers.set(friendId, marker);
        }
    }

    handleError(error) {
        let message = 'Error getting location: ';
        switch(error.code) {
            case error.PERMISSION_DENIED:
                message += "Permission denied";
                break;
            case error.POSITION_UNAVAILABLE:
                message += "Location unavailable";
                break;
            case error.TIMEOUT:
                message += "Request timeout";
                break;
        }
        this.updateStatus(message);
    }

    updateStatus(message) {
        document.getElementById('status').textContent = message;
    }
}

// Initialize when page loads
let tracker;
window.addEventListener('load', () => {
    tracker = new LocationTracker();
});

// Handle share links (e.g. yoursite.com/#LOCABC123)
window.addEventListener('hashchange', () => {
    const code = window.location.hash.slice(1);
    if (code && code.startsWith('LOC')) {
        document.getElementById('shareCode').value = code;
        tracker.trackFriend();
    }
});
