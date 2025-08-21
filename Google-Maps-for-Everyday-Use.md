# Overview
This document explains the basic functionalities in Google Maps, including how it gathers and processes data to give navigation, updates and user contributions. You’ll learn its mechanics, data sources and integration of features such as Street View and traffic detection.

# Table of Contents
1. [What is Google Maps and how does it work?](#What-is-Google-Maps-and-how-does-it-work?)
2. [Contribute photos and reviews in Google Maps](#Contribute-photos-and-reviews-in-Google-Maps)
3. [Add or edit places in Google Maps](#Add-or-edit-places-in-Google-Maps)
4. [Share a specific pinned location](#Share-a-specific-pinned-location)
5. [Navigate indoors in Google Maps](#Navigate-indoors-in-Google-Maps)
6. [Set up multi-stop routes](#Set-up-multi-stop-routes)
7. [Reference](#Reference)

# What is Google Maps and how does it work?
Google Maps is a mapping service that gives satellite and aerial imagery, Street View pictures, and reviews for accurate navigation and exploration. It started as a desktop program in the year 2004 and has now evolved into a web and mobile app after Google bought Where 2 Technologies. Location accuracy comes from GPS, Wi-Fi, and cell signals, while real-time traffic depends on crowdsourced phone data, road sensors, and reports analysed by Artificial Intelligence.

### Example
**Planning a trip from Pune to Bengaluru:** Enter addresses, and Maps calculates distance _(about 844 km)_, ETA _(16 hours)_, and alternatives avoiding tolls. It factors in live traffic, suggesting detours if needed, and shows gas stations along the way.

<div align="left"> 
	<a href="https://www.youtube.com/watch?v=UzbTRC-QoTA"> 
		<img src="https://img.youtube.com/vi/UzbTRC-QoTA/0.jpg" style="width:100%;"> 
	</a> 
</div>

# Contribute photos and reviews in Google Maps

## Prerequisites  
Have a Google account signed in on the Maps app; enable location services for accurate contributions; follow content policies to avoid removal _(no spam or inappropriate material)_.

## Steps to contribute photos and reviews in Google Maps
1. Open **Google Maps** app.  
2. Search for or tap a place on the map.  
3. Scroll to **"Review summary"** and tap **"Add review."**  
4. Rate with stars.
5. Add text _(up to 4,000 characters)_, and tap the **camera icon** to add photos & videos _(under 10MB each)_.
6. Select categories.  
7. Tap **"Post"** to submit.

## Result  
Your review and photos appear publicly on the place's profile after moderation, visible to others with your name and profile info. 

### Example  
**Visiting a cafe:** Search it, rate 4 stars, write _"Cosy spot with great lattes,"_ add a photo of the interior, and post. It shows up in reviews, helping other visitors. 

# Add or edit places in Google Maps

## Prerequisites  
Be signed into a Google account; have location access enabled; know the place's accurate details (address, hours, etc.) for valid suggestions.

## Steps to add or edit places in Google Maps
1. Open Google Maps app.  
2. Search for the **place** or drop a **pin where it's missing.**  
3. Tap **"Suggest an edit"** _(or "Add a missing place" for new ones)_.

![alt](https://github.com/Abhishek-Misal/Technical-Writing---Portfolio/blob/b8e8acc709696b280f07e4fa3b61fd71131632a4/Suggest%20an%20edit.jpeg)

4. Enter or update details like **name, address, category, hours, phone, or website**.  
5. Add photos if needed, then tap **"Submit."**

![alt](https://github.com/Abhishek-Misal/Technical-Writing---Portfolio/blob/64e26e8c7a36d187fa82701177f2ce835fc75d17/Submit.jpeg)

## Result  
Google reviews your suggestion; if approved, the place updates on the map for all users, potentially earning your Local Guide points.

### Example  
**Spotting a new park:** Drop a pin, suggest _"Add a missing place,"_ enter name/address/category as _"Park,"_ add hours, submit. It appears after approval.  

# Share a specific pinned location

## Prerequisites  
Enable location services; have the Maps app installed; ensure recipients have Maps or a browser to open the shared link.

## Steps to share a specific pinned location
1. Open Google Maps app.
2. Tap and hold on the map to **drop a pin** at the spot.
3. **Tap the pin** to see details _(coordinates appear)_.
4. Tap **"Share"** and choose an app _(e.g., Messages)_ or copy the link.

![alt](https://github.com/Abhishek-Misal/Technical-Writing---Portfolio/blob/4b7f716137f2322a026d958e06834d164363349c/Share.jpeg)

5. Send to **contacts**.

## Result
Recipients get a link opening the exact pinned spot in Maps, with options for directions or saving.

### Example  
**Meeting at a beach spot:** Drop a pin on the sand, share via text. Friend opens link, gets directions straight to the pin.

# Navigate indoors in Google Maps

## Prerequisites  
Have the latest Maps app; enable location services _(uses Wi-Fi/beacons for indoor accuracy)_; venue must have submitted floor plans to Google.

## Steps to navigate Indoors in Google Maps
1. Open **Google Maps** and search the venue _(e.g., "Phoenix Marketcity Pune")_.

![alt](https://github.com/Abhishek-Misal/Technical-Writing---Portfolio/blob/4b7f716137f2322a026d958e06834d164363349c/Indoor%20Nav%201.jpeg)

2. **Zoom in** until floor plans appear.
3. Tap the **level switcher** to select floors.
4. Enter a **specific spot** _(e.g., "Taco bell")_ and tap **"Directions."**

![alt](https://github.com/Abhishek-Misal/Technical-Writing---Portfolio/blob/4b7f716137f2322a026d958e06834d164363349c/Indoor%20Nav%202.jpeg)

5. Choose walking mode and tap **"Start."**

## Result
Turn-by-turn guidance shows on the indoor map, with arrows for elevators/stairs, leading you to the destination.

### Example
**At a mall:** Search store on level 2, select floor, get directions from entrance—app guides via escalators to the shop.

# Set up multi-stop routes

## Prerequisites  
Sign into Google account; enable traffic layer for real-time updates; limit to 10 stops _(including start/end)_.

## Steps to set up multi-stop routes
1. Open Google Maps and tap **"Directions."**  
2. Enter **start **and **first **destination.  
3. Tap **three dots** > **"Add stop,"** enter next address.  
4. Repeat for up to 9 stops; drag to reorder.  
5. Tap **"Done"** and **"Start"** for navigation.

## Result  
App provides optimized ETA and directions, rerouting if traffic changes, with each stop removed upon arrival.  

### Example  
**Errands:** Start home, add grocery, bank, pharmacy; reorder for shortest path—app navigates sequentially, saving time.


# Reference

This section lists key resources for Google Maps, including APIs, features, and updates as of 2025, in a table for quick lookup.  

| Category | Details |  
|----------|---------|  
| APIs | Routes API (replaces Directions/Distance Matrix March 2025): Faster responses, toll info, eco-routes. Places API (New): Enhanced search, details. JavaScript API v3.61: Telemetry, clustering. |  
| Features | Indoor Live View: AR navigation in malls/airports (expanded cities). Cloud-based styling: Customizable palettes/pins. Offline maps: Download areas. Voice navigation: Hands-free. |  
| Updates 2025 | Pricing: $200 credit granular per SKU; volume discounts. Deprecations: Heatmap Layer (May 2026); TLS 1.1 (March). New: Pollen/air quality data; solar potential. |  
| Documentation | developers.google.com/maps: Code samples, migration guides. support.google.com/maps: User help, policies. |  
| Pricing | Pay-as-you-go; free tiers (e.g., 50k map loads/month). Check cloud.google.com/maps-platform/pricing.
