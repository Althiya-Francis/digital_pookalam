Pookalam Design : with Background Video

This project is a simple HTML + CSS + JavaScript webpage that features:

A fullscreen background video.

A centered button with gradient styling and hover effects.
<img width="538" height="931" alt="Screenshot 2025-09-01 201029" src="https://github.com/user-attachments/assets/b84ed2bd-a063-435d-88ac-fd7468be63f1" />

Background music that starts when the button is clicked.

A redirect to another page (design.html) after the button is clicked.

Features

🎥 Background Video (index.mp4) fills the screen.

🎵 Background Music (music.mp3) loops after being triggered.

🎨 Animated Button with hover effects.

🔀 Navigation to design.html when the button is clicked.

Project Structure
project-folder/
│── index.html        # Main webpage
│── index.mp4         # Background video
│── music.mp3         # Background music
│── design.html       # Redirect target page

How It Works

The index.html file loads a background video (index.mp4).

A button ("Design") is displayed in the center of the screen.

When the button is clicked:

The background music (music.mp3) starts playing.

The user is redirected to design.html.

Setup Instructions

Place your video file (index.mp4) and audio file (music.mp3) in the same directory as index.html.

Create a design.html file (your custom design page).

Open index.html in any modern browser.

Browser Compatibility


✅ Chrome

✅ Firefox

✅ Edge

✅ Safari

⚠️ Some browsers block autoplay with sound. The music in this project is triggered only when the user clicks the button, ensuring compatibility.

Customization

Change the video by replacing index.mp4.

Change the music by replacing music.mp3.

Update the button text and style in the .btn CSS class.

Modify the redirect URL inside the script:

window.location.href = 'design.html';
<img width="1864" height="860" alt="Screenshot 2025-09-01 201106" src="https://github.com/user-attachments/assets/81198cbc-17b4-4ba4-9011-d548c6befb78" />


Pookalam Designs

A simple HTML + CSS webpage to showcase and navigate between Pookalam (floral) designs.

Features

🌸 Gradient background with festive theme

🖼️ Responsive grid layout for designs

✨ Hover effects on cards

🔗 Clickable cards linking to detail pages

Structure
design.html       # Main page
d1.png - d4.png   # Design thumbnails
e2.html - e5.html # Detail pages

Usage

Open design.html in a browser.

Click a design card to view its detail page.

Add more designs by duplicating a .card block and updating the image + link.
<img width="1490" height="899" alt="Screenshot 2025-09-01 201128" src="https://github.com/user-attachments/assets/786bec21-5f9c-41d3-8bb7-9cb9597206ff" />
🌼 Mandala Flower Designer

An interactive HTML5 Canvas app for creating and customizing mandala-style flower patterns.

Features

🎨 Color Palette with solid colors & gradients

🌸 Adjustable petal count and layer count

🛠️ Tools: Petal, Layer, Center

✨ Hover + click painting of shapes

🔄 Reset option

📸 Export as PNG

Usage

Open index.html in a browser.

Select a tool and color from the side panel.

Click on petals, layers, or center to color them.

Adjust sliders to change petals/layers.

Use Reset to start over or Export PNG to save.
