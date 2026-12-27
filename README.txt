DOOH CAFE WEBSITE - HOW TO RUN IT ON YOUR PC
============================================

You need Node.js (version 20 or newer) on your PC.
1. Go to https://nodejs.org and install the "LTS" version. Keep clicking Next.
2. Unzip this folder somewhere easy, for example on your Desktop.

To open the site:
3. Open the "dooh-cafe" folder.
4. Click the address bar at the top of the folder window, type  cmd  and press Enter.
   A black window opens.
5. Type these two lines. Press Enter after each line. Wait for it to finish.

   npm install
   npm run dev

6. Open your web browser and go to:  http://localhost:3000
7. To stop the site, go back to the black window and press  Ctrl + C .

NOTES
- The site needs a working internet connection the first time, to download
  the building blocks in "npm install". After that it runs offline.
- Prices, the order form and the drink photos are placeholders for now.
  The order form takes no payment.

FILES IN THIS FOLDER
- index.html      the page text and layout
- src/            the styles, the 3D scene and the order logic
- public/assets/  the drink photos
