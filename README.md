# Timely: Your One-Stop Productivity Hub

**Currently in inception phase. Work starting in September 2026**

Timely is a clean, all-in-one productivity dashboard built on the MERN stack. Instead of jumping between separate apps for your calendar, tasks, habits, and timers, Timely brings your complete daily routine & associated utilities together into a single, seamless workspace.

---

## 👁️ Vision & Philosophy

Timely is designed to adapt perfectly to where you are working:

- **The "Second Monitor" Desktop Layout:** Built to sit permanently open on an extra screen. It gives you a clear, glanceable look at your day, tasks, and timers without you having to dig through browser tabs and applications.
- **Mobile PWA Accessibility:** Works as a lightweight Progressive Web App (PWA) on your phone. It is optimized for quick touch controls, tracking habits, and on-the-go availability when you are away from your desk.

---

## 📊 Core Features

| Feature              | Desktop Implementation                                                                                                       | Mobile PWA Layout                                      |
| :------------------- | :--------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------- |
| **Clock & Weather**  | Large, ambient time & date display with local weather updates. Additional Clock utilities such as timer, alarms & stopwatch. | Compact header widget.                                 |
| **Calendar**         | Full drag-and-drop grid for time-blocking your day.                                                                          | Clean, scrollable list of today's agenda.              |
| **Task Manager**     | Simple Tasks List with basic functionalities, sorted based on Priority levels.                                               | Swipe-to-complete vertical task stack.                 |
| **Habit Tracker**    | Visual consistency grid showing weekly and monthly streaks.                                                                  | Quick-tap logging circles for fast tracking.           |
| **Goal Settings**    | Quick Overview of Life/Year-end Goals & Priorities along with short term focus points                                        | Simpler View showing the Goals in a looping animation. |
| **Quick Access Bar** | A quick access search bar to easily access key functions, components and utilites such as calculator, stopwatch, etc.        | Added as quick searc bar at the bottom of the screen   |

---

## Sample View of the Application (AI Generated)

![AI Generated Sample View of the application in desktop and mobile layout](./src/assets/project-sample-view.png)

## 🛠️ Tech Stack & Architecture

Timely splits frontend responsiveness from secure, reliable backend cloud storage.

```
+-------------------------------------------------------+
|                    React Frontend                     |
|         (Tailwind CSS v4.3 + PWA Integration)         |
+--------------------------+----------------------------+
|  HTTPS / WebSockets
v
+-------------------------------------------------------+
|                  Express / Node.js API                |
|                    (JWT Auth Layer)                   |
+--------------------------+----------------------------+
|  Mongoose ODM
v
+-------------------------------------------------------+
|                    MongoDB Atlas                      |
|                  (Cloud Database)                     |
+-------------------------------------------------------+
```

### Key Integrations

- **Styling:** Tailwind CSS v4.3 for quick, responsive themes (Light/Dark mode) and fluid micro-interactions.
- **Weather:** OpenWeatherMap API for live local climate data.
- **Alerts:** Web Notifications API for desktop and mobile timer rings.
- **PWA Setup:** A standard `manifest.json` and customized Service Workers for offline caching and fast load times.

---

## 🗺️ Technical Roadmap

Development is broken into four distinct, logical phases starting in **September 2026**:

### Phase 1: Database & Backend Core

- [ ] Set up the GitHub repository and configure MongoDB models (Users, Tasks, Habits, Events).
- [ ] Build fundamental Express.js CRUD routes for all data items.
- [ ] Implement central error handling and request validation.

### Phase 2: Frontend Dashboard Shell

- [ ] Build the desktop dashboard layout using Tailwind CSS v4.3 layout systems.
- [ ] Set up client-side state management (e.g., Zustand) to coordinate data between widgets.
- [ ] Build interactive components (e.g., the clock utilities, habit toggle buttons).

### Phase 3: Auth & Offline Sync

- [ ] Implement user signups and logins using JSON Web Tokens (JWT) stored securely.
- [ ] Build a local-first storage buffer so users can add tasks while offline.
- [ ] Connect the background network sync layer to save data to the cloud when the internet returns.

### Phase 4: PWA Optimization & Launch

- [ ] Configure the PWA manifest and service worker caching scripts.
- [ ] Wire up real-time browser push notifications for timers and habits.
- [ ] Run final cross-device responsiveness checks on mobile, tablet, and desktop screens.

---

## 🔒 Data Sync & Conflict Handling

To keep data safe and accessible, Timely requires a verified user login. Your stats and schedules back up automatically to the secure cloud.

> 💡 **Technical Consideration: Offline Changes**
>
> If you make changes offline on your phone while the desktop dashboard is still open, data conflicts can happen. Timely uses a **Last-Write-Wins (LWW)** strategy. Every update carries an accurate timestamp. The app updates the UI instantly for a smooth experience, and the database automatically applies the newest save if multiple devices update the same item.

---

## 🚀 Future-Proofing Goals

Once the core features are live, Timely is built to scale into these areas:

1.  **Data Export & Visual Insights:** Clean charts showing your habit completion rates over time, alongside a feature to export data to a CSV file for personal tracking and additional backup.
2.  **Google Calendar Integration:** A 2-way background sync to bring your external work or school schedules right into your Timely calendar grid.
3.  **AI Enabled Auto Analysis:** A lightweight & periodic AI analysis that helps you understand the trends in your productivity and suggests actionable improvements.

> **Note:** Since this project is currently in the inception phase, this overview document will go through regular major changes as and when needed, since this is not the final project and implementation plan. Once the project is finalized and work is started, this document will go through only minor changes to enhance this document for better understanding of the project.
