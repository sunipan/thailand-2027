# Stay comparison data (checked live Dec 12, 2026)
Sources: google-north/south/lanta.json (Google Hotels, cheapest free-cancellation site), airbnb.json (re-verified amenities),
hotels.json (earlier Booking.com pass, kept where Google had no duplicate), lake.json (Cheow Lan rafts, unscored).
stays.csv / stays-ranked.json: merged and ranked per stop.
Score (0-100) = 35% location (walk to the stop's anchor; 0 m=100, 2.5 km=0; unknown=50) + 25% cost (vs per-stop cap)
+ 20% amenities (pool 45, air-con 20, breakfast 15, balcony 10, kitchen 10) + 15% rating (8.0-10, weighted by review count) + 5% free cancellation.
