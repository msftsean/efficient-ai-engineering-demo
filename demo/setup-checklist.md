# Setup Checklist: Pre-Presentation Preparation

**Use this checklist to ensure flawless execution on presentation day**

---

## 📅 Timeline

- **1 Week Before:** Technical preparation
- **1 Day Before:** Full dry run
- **2 Hours Before:** Final setup
- **15 Minutes Before:** Go-live checks

---

## 1️⃣ One Week Before Presentation

### Technical Setup

- [ ] **Install/Update GitHub Copilot**
  ```bash
  # VS Code: Check for Copilot extension updates
  # Verify you have Claude Sonnet 4.5 access
  ```

- [ ] **Verify Azure/OpenAI Access**
  - [ ] GitHub Copilot subscription active
  - [ ] Can access Claude Sonnet 4.5 model
  - [ ] No API rate limits or restrictions

- [ ] **Clone Repository**
  ```bash
  git clone https://github.com/msftsean/efficient-ai-engineering-demo.git
  cd efficient-ai-engineering-demo
  ```

- [ ] **Review All Materials**
  - [ ] Read run-of-show.md thoroughly
  - [ ] Study presenter-notes.md
  - [ ] Review backup-presentation.md
  - [ ] Familiarize with PRP

### Content Preparation

- [ ] **Customize PRP for ESRI**
  - [ ] Update company references
  - [ ] Adjust use case specifics
  - [ ] Add ESRI-specific terminology
  - [ ] Verify all acceptance criteria

- [ ] **Prepare Slides**
  - [ ] Create PowerPoint/Keynote from slide-deck.md
  - [ ] Add company logos
  - [ ] Insert diagrams/screenshots
  - [ ] Test all transitions

- [ ] **Identify Volunteer**
  - [ ] Confirm John (or alternative) availability
  - [ ] Send interview questions in advance
  - [ ] Brief them on format (10 min, 5 questions)
  - [ ] Get their technical background

### Test Build

- [ ] **Build Application Once**
  ```bash
  mkdir test-build
  cd test-build
  # Feed PRP to Copilot
  # Time the build
  # Note any issues
  ```

- [ ] **Document Build Time**
  - Actual time: ______ minutes
  - Files generated: ______ files
  - Any errors: ____________

- [ ] **Test Demo App**
  ```bash
  pip install -r requirements.txt
  python -m src.utils.data_generator
  streamlit run src/ui/app.py
  ```
  - [ ] All tabs work
  - [ ] Map visualization displays
  - [ ] Agent execution completes
  - [ ] No errors in console

---

## 2️⃣ One Day Before Presentation

### Create Backup Materials

- [ ] **Build Complete Backup Application**
  ```bash
  mkdir backup-app
  cd backup-app
  # Build complete app using PRP
  # Test thoroughly
  # Keep in separate folder
  ```

- [ ] **Verify Backup App Works**
  - [ ] All agents execute successfully
  - [ ] UI launches without errors
  - [ ] Demo data generates correctly
  - [ ] All four tabs functional

- [ ] **Take Screenshots**
  ```
  screenshots/
  ├── copilot-starting.png
  ├── structure-created.png
  ├── agents-building.png
  ├── complete-project.png
  ├── dashboard-tab.png
  ├── results-tab.png
  ├── agent-monitor-tab.png
  └── sre-dashboard-tab.png
  ```

- [ ] **Optional: Record Video**
  - [ ] Screen recording of successful build (2-3 min)
  - [ ] Recording of working demo (5 min)
  - [ ] Save as backup

### Technical Environment

- [ ] **Update All Software**
  ```bash
  # Update VS Code
  # Update Python (ensure 3.10+)
  # Update pip
  pip install --upgrade pip
  # Update Copilot extension
  ```

- [ ] **Configure Screen Layout**
  - [ ] Test dual monitor setup
  - [ ] Configure VS Code layout (split panes)
  - [ ] Set presentation mode (hide distractions)
  - [ ] Test screen sharing

- [ ] **Prepare VS Code Workspace**
  ```
  .vscode/
  ├── settings.json    # Copilot enabled, font size large
  ├── extensions.json  # Required extensions
  └── launch.json      # Debug configurations
  ```

- [ ] **Create Terminal Shortcuts**
  ```bash
  # .bashrc or .zshrc aliases
  alias cc-demo="cd ~/spatial-anomaly-detection"
  alias cc-install="pip install -r requirements.txt"
  alias cc-generate="python -m src.utils.data_generator"
  alias cc-run="streamlit run src/ui/app.py"
  ```

### Presentation Deck

- [ ] **Finalize Slides**
  - [ ] All content complete
  - [ ] Timing annotations added
  - [ ] Transitions smooth
  - [ ] No typos

- [ ] **Export Backup Formats**
  - [ ] PDF version (in case software fails)
  - [ ] Print key slides to notecards
  - [ ] Have on USB drive
  - [ ] Upload to cloud (Google Drive, OneDrive)

- [ ] **Add Presenter Notes**
  - [ ] Timing cues on each slide
  - [ ] Key talking points
  - [ ] Transition phrases
  - [ ] Energy level reminders

### Practice Run

- [ ] **Full Dry Run (90 minutes)**
  - [ ] Start to finish, timed
  - [ ] Speak everything out loud
  - [ ] Practice transitions
  - [ ] Note timing on each section

- [ ] **Record Yourself (Optional)**
  - [ ] Watch for filler words
  - [ ] Check energy levels
  - [ ] Note areas to improve
  - [ ] Time each section accurately

- [ ] **Practice Pivot to Backup**
  - [ ] Rehearse the transition script
  - [ ] Switch to backup app smoothly
  - [ ] Complete backup flow
  - [ ] Time the backup version

### Logistics

- [ ] **Confirm Meeting Details**
  - [ ] Date: ______________
  - [ ] Time: ______________ (in your timezone)
  - [ ] Duration: 90 minutes
  - [ ] Platform: Microsoft Teams / Zoom / etc.
  - [ ] Meeting link: ______________

- [ ] **Test Meeting Platform**
  - [ ] Join test meeting
  - [ ] Test screen sharing
  - [ ] Test audio/video
  - [ ] Test chat functionality
  - [ ] Verify recording capability (if applicable)

- [ ] **Send Pre-Meeting Email**
  ```
  Subject: Tomorrow's AI Engineering Workshop - Pre-Work

  Hi [John/Team],
  
  Looking forward to our workshop tomorrow! Quick items:
  
  1. [John] - attached are the 5 interview questions
  2. Please have VS Code visible if following along
  3. We'll be building live, so expect interactive demos
  4. Duration: 90 minutes sharp
  
  See you tomorrow!
  [Your name]
  ```

---

## 3️⃣ Two Hours Before Presentation

### Computer Setup

- [ ] **Close All Unnecessary Apps**
  - [ ] Quit Slack, email, messaging
  - [ ] Close browser tabs (except demo)
  - [ ] Disable notifications
  - [ ] Close anything not presentation-related

- [ ] **Organize Desktop**
  - [ ] Clean desktop (remove clutter)
  - [ ] Hide icons (if possible)
  - [ ] Professional wallpaper
  - [ ] Hide dock/taskbar (presentation mode)

- [ ] **Launch Required Apps**
  ```
  Open and position:
  ✓ VS Code (left side, 40%)
  ✓ Presentation slides (right side, 60%)
  ✓ Browser with localhost:8501 tab
  ✓ Terminal window (background)
  ✓ Notes (on second monitor)
  ```

- [ ] **Configure VS Code for Presentation**
  ```json
  // Settings for demos
  {
    "editor.fontSize": 18,
    "terminal.integrated.fontSize": 16,
    "workbench.colorTheme": "GitHub Light",
    "editor.minimap.enabled": false,
    "workbench.statusBar.visible": true,
    "editor.lineNumbers": "on"
  }
  ```

- [ ] **Disable Auto-Save (Important!)**
  - [ ] Turn off VS Code auto-save
  - [ ] Turn off auto-formatting on save
  - [ ] Reason: Don't want unexpected changes during demo

### Demo Environment

- [ ] **Create Fresh Project Folder**
  ```bash
  mkdir ~/Desktop/spatial-anomaly-demo
  cd ~/Desktop/spatial-anomaly-demo
  git init
  ```

- [ ] **Open in VS Code**
  ```bash
  code ~/Desktop/spatial-anomaly-demo
  ```

- [ ] **Verify Copilot Works**
  - [ ] Create test file
  - [ ] Type `// function to add two numbers`
  - [ ] Verify Copilot suggests code
  - [ ] Delete test file

- [ ] **Have PRP Ready to Paste**
  - [ ] Open PRP in separate text editor
  - [ ] Verify it's the ESRI-customized version
  - [ ] Have it ready for copy/paste
  - [ ] Test paste in Copilot Chat (don't submit yet)

### Backup Preparation

- [ ] **Verify Backup App Location**
  ```bash
  ls ~/Desktop/backup-app
  # Should see complete project
  ```

- [ ] **Launch Backup App Once**
  ```bash
  cd ~/Desktop/backup-app
  streamlit run src/ui/app.py
  # Verify it works
  # Close it
  ```

- [ ] **Have Backup Easily Accessible**
  - [ ] Know exact folder path
  - [ ] Have folder favorited in Finder/Explorer
  - [ ] Practice opening it quickly
  - [ ] Keyboard shortcut if possible

### Materials Organization

- [ ] **Second Monitor Setup**
  ```
  Monitor 2 (Your Eyes Only):
  ├── presenter-notes.md (open in text editor)
  ├── run-of-show.md (for timing reference)
  ├── backup-presentation.md (just in case)
  ├── troubleshooting.md (emergency guide)
  └── Timer app (visible)
  ```

- [ ] **Phone Setup**
  - [ ] Charge to 100%
  - [ ] Set 8 timers (5, 10, 5, 30, 5, 20, 10, 5 min)
  - [ ] Silent mode ON
  - [ ] Vibrate ON (for timer alerts)
  - [ ] Backup: watch/clock visible

- [ ] **Paper Backup**
  - [ ] Print run-of-show (single page)
  - [ ] Print key talking points
  - [ ] Print emergency pivot script
  - [ ] Have pen ready

### Personal Preparation

- [ ] **Physical Setup**
  - [ ] Water bottle filled and nearby
  - [ ] Coffee/tea ready
  - [ ] Snacks nearby (for energy)
  - [ ] Comfortable chair
  - [ ] Good lighting on face
  - [ ] Camera angle tested

- [ ] **Bathroom Break**
  - [ ] Go now!
  - [ ] Seriously, go now

- [ ] **Mental Preparation**
  - [ ] Review key messages
  - [ ] Practice opening line
  - [ ] Practice pivot script (just in case)
  - [ ] Deep breathing exercises
  - [ ] Positive visualization

### Communication

- [ ] **Send Reminder to John**
  ```
  Hi John, 
  
  Quick reminder - workshop in 2 hours!
  We'll start with your interview at [TIME].
  No prep needed - just bring your expertise.
  
  See you soon!
  ```

- [ ] **Update Your Status**
  - [ ] Slack: "In presentation - DND"
  - [ ] Teams: "Presenting"
  - [ ] Email: Out of office auto-reply (optional)

---

## 4️⃣ Fifteen Minutes Before Presentation

### Final Checks

- [ ] **Join Meeting 10 Minutes Early**
  - [ ] Join as soon as link opens
  - [ ] Test audio immediately
  - [ ] Test video immediately
  - [ ] Test screen share

- [ ] **Audio/Video Test**
  ```
  Check:
  ✓ Microphone working and unmuted
  ✓ Speakers/headphones working
  ✓ Camera on and positioned well
  ✓ Lighting is good
  ✓ Background is clean/blurred
  ```

- [ ] **Screen Share Test**
  - [ ] Share entire screen
  - [ ] Verify VS Code visible
  - [ ] Verify slides visible
  - [ ] Check if system notifications show
  - [ ] Hide notifications if they do
  - [ ] Stop screen share

- [ ] **Verify Materials**
  ```
  On Screen:
  ✓ VS Code with empty project
  ✓ Copilot Chat panel open
  ✓ Slides deck ready (slide 1)
  ✓ Browser with blank tab
  
  On Second Monitor:
  ✓ Presenter notes visible
  ✓ Timer ready
  ✓ Water bottle nearby
  ```

- [ ] **Have These Ready to Open**
  - [ ] PRP text file (ready to copy)
  - [ ] Backup app folder (easy to access)
  - [ ] Terminal with path ready
  - [ ] Browser for Streamlit

### Mental State

- [ ] **Quick Review**
  - [ ] Opening line memorized
  - [ ] First question to John memorized
  - [ ] Pivot script memorized (backup)
  - [ ] Closing message memorized

- [ ] **Breathing Exercise**
  - [ ] 4 deep breaths
  - [ ] 4 seconds in, 4 seconds hold, 4 seconds out
  - [ ] Repeat 4 times
  - [ ] Feel centered

- [ ] **Energy Check**
  - [ ] Smile (releases endorphins)
  - [ ] Stand up and stretch
  - [ ] Shoulder rolls
  - [ ] Neck stretches
  - [ ] Shake out hands

### Final Final Checks

- [ ] **Phone**
  - [ ] Silent mode ✓
  - [ ] Timers ready ✓
  - [ ] Placed nearby ✓

- [ ] **Desktop**
  - [ ] All unnecessary apps closed ✓
  - [ ] Only presentation materials visible ✓
  - [ ] Professional appearance ✓

- [ ] **Yourself**
  - [ ] Bathroom? ✓
  - [ ] Water? ✓
  - [ ] Comfortable? ✓
  - [ ] Confident? ✓

---

## 🎬 Go-Live Countdown

### T-minus 5 minutes

> **Breathe. You're prepared. You've got this.**

- [ ] Confirm participants are joining
- [ ] Greet people as they arrive
- [ ] Small talk if appropriate
- [ ] Stay calm and friendly

### T-minus 2 minutes

> **Final check. Everything ready.**

- [ ] All materials in place
- [ ] Screen share tested and stopped
- [ ] Audio confirmed working
- [ ] Camera angle good
- [ ] Ready to start slide 1

### T-minus 1 minute

> **Get in the zone. This is your moment.**

- [ ] Take one last deep breath
- [ ] Smile
- [ ] Sit up straight
- [ ] Hands ready on keyboard
- [ ] Start timer 1 (5 minutes)

### T-minus 0

> **SHOWTIME! Let's build something amazing.**

**Opening line:**
> "Good morning everyone! In the next 90 minutes, you're going to watch us build a production-quality multi-agent AI system from scratch..."

---

## ✅ Success Criteria

You're ready to present if:

- ✅ Copilot is working
- ✅ Backup app is ready
- ✅ Screen sharing works
- ✅ Audio/video confirmed
- ✅ All materials accessible
- ✅ Timers set
- ✅ Notes visible
- ✅ Confident and energized

---

## 🚨 Emergency Contacts

Have these numbers/contacts ready:

- **Microsoft Support:** _____________
- **GitHub Copilot Support:** _____________
- **IT Help Desk:** _____________
- **Backup Presenter (if you have one):** _____________

---

## 📊 Post-Presentation Checklist

### Immediately After

- [ ] Thank everyone
- [ ] Share repository link in chat
- [ ] Schedule follow-up ADS
- [ ] Save chat transcript

### Within 24 Hours

- [ ] Send follow-up email with materials
- [ ] Share recording (if applicable)
- [ ] Update repository based on feedback
- [ ] Schedule next steps with ESRI

### Self-Improvement

- [ ] Note what worked well
- [ ] Note what to improve
- [ ] Update this checklist based on experience
- [ ] Share learnings with team

---

## 🎯 Remember

> "Success is where preparation and opportunity meet."

You've prepared. Now go seize the opportunity! 🚀

**Good luck!** (Though with this preparation, you don't need it!)
