# Frontend Mentor - Bento Grid Solution

This is a solution to the Bento Grid challenge on Frontend Mentor. This project was developed using a combination of **Bootstrap** utility frameworks and **CSS Grid** architecture.

---

### Structural Challenges & Resolutions
The primary roadblock encountered during development was implementing asymmetrical row spans natively via standard Bootstrap column structures. While flex rows easily handle vertical stacks on mobile screens, they cannot easily replicate grid heights on desktop windows. To overcome this, I used Bootstrap's grid system and implemented native **CSS Grid**. This allowed me to draw an explicit desktop layout map. 

### Key Lesson
**Framework Complementing:** figured out how to mix CSS Grid layouts with Bootstrap utility classes (`d-flex`, `text-center`, typography scales) without causing layout conflicts.

---

## 📂 Project Structure
```text
├── assets/
│   └── images/
│       ├── illustration-ai-content.webp
│       ├── illustration-audience-growth.webp
│       ├── illustration-consistent-schedule.webp
│       ├── illustration-create-post.webp
│       ├── illustration-five-stars.webp
│       ├── illustration-grow-followers.webp
│       ├── illustration-multiple-platforms.webp
│       └── illustration-schedule-posts.webp
├── index.html
├── style.css
└── README.md
```