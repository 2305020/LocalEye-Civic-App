📍 LocalEye - Civic Issue Reporting App

A location-based Android app that allows users to report, monitor, and escalate civic issues to the appropriate municipal departments in their area.

📱 Key Features
1. Map View & Real-Time Feed

The application starts with an interactive map powered by OpenStreetMap, showing nearby reported issues. A live feed keeps updating continuously using a real-time database connection.

<img src="https://github.com/user-attachments/assets/a4fa9ecb-cdce-4cae-a996-f00fdaa8d203" width="250" /> <img src="https://github.com/user-attachments/assets/430953c3-9004-41c8-bf90-21376dabc326" width="250" />

2. Upvoting System & Priority Sorting

Users can support issues by upvoting them. Once a report crosses 10 upvotes, it is automatically pushed higher in the feed, marking it as a priority concern.

<img src="https://github.com/user-attachments/assets/e96ae2f4-a5e1-412e-8e26-399179708f87" width="250" />


3. Smart Issue Routing & Twitter Integration

Based on the selected category (such as potholes or waste management), the app identifies the responsible authority. Users can also generate a pre-filled tweet including location details and relevant government handles for quick escalation.

<img src="https://github.com/user-attachments/assets/6cb116c6-2866-4027-9e30-1b105dafa583" width="250" /> <img src="https://github.com/user-attachments/assets/2d0e1dd5-54f3-4cd4-985e-74c8799f326a" width="250" /> <img src="https://github.com/user-attachments/assets/737a91b7-b89c-4772-94b4-3ef8b0512da0" width="250" />


4. Issue Submission Form

Users can report problems through a simple form that collects details like title, category, exact GPS location, and optionally an image as proof.

<img src="https://github.com/user-attachments/assets/03639e4a-181f-42c6-9caf-83cff3dae04c" width="250" />


5. Settings & User Preferences

Includes a dedicated settings section for managing account details and app preferences. Also supports a dark mode option that updates the UI instantly without requiring a restart.

<img src="https://github.com/user-attachments/assets/57743194-05bb-49ce-95cb-d4748f59511f" width="250" />


🛠️ Tech Stack

Frontend & App Architecture
Language: Java, XML
Framework: Android SDK
Architecture Pattern: Single Activity using Navigation Component
UI Components: Material Design, RecyclerView, SharedPreferences
Backend & Database
Database: Firebase Firestore (Real-time NoSQL database)
Authentication: Firebase Authentication (User login & session handling)
Location & Maps
Map Integration: OSMDroid (OpenStreetMap)
Location Services: Google Fused Location Provider, Android Geocoder
Media & External Services
Image Handling: Glide (efficient image loading & caching), Cloudinary API
External Integration: Android Implicit Intents (Twitter/X sharing)