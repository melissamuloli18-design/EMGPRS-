# Campsite Commander

Campsite Commander is a robust inventory management application designed for outdoor enthusiasts to track their camping gear and food supplies effectively.

## Features

-   **Thematic Splash Screen**: A 3-second entry screen featuring the "Campsite Commander" logo (Pine Tree) and title.
-   **Gear Entry**: Add items with details including Name, Category, Quantity, and specific Comments.
-   **Dynamic Inventory Tracking**: Real-time calculation of the total number of items packed using efficient loops.
-   **Detailed Checklist**: A scrollable overview of all gear, categorized and detailed for easy packing.
-   **Nature-Themed UI**: A custom "Dark Mode" palette (Forest Green, Earth Brown, Dark Background) designed for outdoor use.

## Technical Implementation

### Data Management
The app utilizes **Parallel Arrays** to manage gear data. This ensures synchronized storage of item attributes:
- `itemNames`: String array for gear names.
- `categories`: String array for classification (e.g., Shelter, Food, Safety).
- `quantities`: Integer array for counts.
- `comments`: String array for specific notes (e.g., "Check batteries").

### Key Programming Concepts
-   **Loops**: Used for calculating total item counts and generating the formatted checklist string.
-   **Navigation**: Intent-based transitions between the Splash Screen, Main Entry, and Detailed View.
-   **Resource Management**: Full use of `strings.xml` for localization support and `colors.xml` for thematic styling.
-   **Parallel Logic**: Functions within `DataStorage` ensure all arrays are updated simultaneously to maintain data integrity.

## Getting Started

1.  Launch the app and wait for the **Splash Screen**.
2.  On the **Main Screen**, enter your gear details.
3.  Click **"Add to List"** to save your item.
4.  View your **"Total items packed"** update automatically.
5.  Navigate to **"View Checklist"** and click **"Show All Gear"** to see your full inventory.
6.  Use **"Back to Base"** to return and add more gear.

---
*Developed for outdoor adventurers who want to stay organized under the stars.* 
