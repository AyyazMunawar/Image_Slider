# Image Slider — Superhero Archives

A cinematic superhero image slider built with vanilla HTML, CSS, and JavaScript. Four heroes — Daredevil, Punisher, Batman, and Thor — each get a full-screen slide with autoplay, story modals, and background music. A learning project from my web development practice series.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)




## Features

- 4 full-screen hero slides (Daredevil, Punisher, Batman, Thor) with animated transitions
- Autoplay every 5 seconds with a progress bar and pill indicators that show slide timing
- Pause/play control, plus pause on hover
- Navigation via arrows, pill indicators, keyboard arrow keys, and touch swipe
- "Story" modal for each hero with a focus trap, `inert` background, and Escape-to-close
- Background music toggle
- Separate responsive stylesheet for smaller screens

## Tech Stack

- HTML5 (semantic structure, ARIA labels)
- CSS3 (animations, transitions, responsive layout)
- Vanilla JavaScript (no frameworks or libraries)

## How to Run

```bash
git clone https://github.com/AyyazMunawar/Image_Slider.git
cd Image_Slider
```

Then open `index.html` in your browser. No build step or server needed.

## Project Structure

```
Image_Slider/
├── index.html       # Slides and story modal markup
├── style.css        # Main styling and slide animations
├── responsive.css   # Responsive adjustments
├── script.js        # Slider logic, autoplay, modal, music toggle
└── images/          # Hero artwork and audio
```

## What I Learned

- Building a slider state machine in vanilla JS (current index, direction-aware exit animations)
- Timing autoplay with a progress bar that stays in sync with the slide timer
- Handling touch swipe, keyboard navigation, and hover-pause without conflicts
- Making a modal accessible: focus trap, `inert`, and returning focus on close

## Future Improvements

- Add `aria-hidden`/`inert` to inactive slides so keyboard focus stays on the visible slide
- Pause the pill indicator timer on hover, matching the progress bar
- Lazy-load slide images and compress artwork for faster first paint

## Author

**Ayyaz Munawar** — BSIT student learning web development
GitHub: [@AyyazMunawar](https://github.com/AyyazMunawar)

## License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).
