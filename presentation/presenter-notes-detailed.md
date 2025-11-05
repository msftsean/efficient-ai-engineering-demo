# Presenter Notes with Exact Timing Cues
## AI Engineering Workshop for ESRI - 90-Minute Interactive Format

---

## PRE-PRESENTATION SETUP (T-60 minutes)

### Technical Setup Checklist

#### Screen Configuration:
```
Primary Monitor (What audience sees):
┌─────────────────────────────────────┐
│ PRESENTATION MODE                   │
├─────────────────────────────────────┤
│                                     │
│  [VS Code - Left 40%]              │
│  [Slides - Right 60%]               │
│                                     │
└─────────────────────────────────────┘

Secondary Monitor (Your view):
┌─────────────────────────────────────┐
│ PRESENTER VIEW                      │
├─────────────────────────────────────┤
│  • Timer (large, visible)           │
│  • Current/Next slide preview       │
│  • Notes for current slide          │
│  • Emergency backup button          │
└─────────────────────────────────────┘
```

#### Terminal Preparation:
```bash
# Terminal 1: Main workspace
cd ~/spatial-anomaly-demo
source venv/bin/activate

# Terminal 2: Backup demo (pre-built)
cd ~/spatial-anomaly-demo-backup
source venv/bin/activate

# Terminal 3: Monitoring
watch -n 1 'ps aux | grep python'
```

#### VS Code Setup:
- New window, empty workspace
- GitHub Copilot enabled and tested
- Chat panel open on right side
- File explorer visible
- PRP ready in a file (hidden until needed)

#### Browser Setup:
- Tab 1: Blank (for Streamlit)
- Tab 2: GitHub repo (for reference)
- Tab 3: Azure portal (for discussion)
- All other tabs closed

---

## TIMING MASTER REFERENCE

### Overall Structure
```
[00:00 - 05:00]  Opening & Challenge           [5 min]
[05:00 - 15:00]  MetaPrompt Interview          [10 min]
[15:00 - 20:00]  PRP Generation & Build Start  [5 min]
[20:00 - 50:00]  Teaching + Checkpoints        [30 min]
[50:00 - 55:00]  Code Walkthrough              [5 min]
[55:00 - 75:00]  Live Demo                     [20 min]
[75:00 - 85:00]  ESRI Application Discussion   [10 min]
[85:00 - 90:00]  Wrap-Up & Next Steps          [5 min]
```

---

## MINUTE-BY-MINUTE SCRIPT

---

### [00:00 - 01:00] SLIDE 1: Title Slide

**⏱️ START TIMER NOW**

**Action Items:**
- ✅ Ensure screen sharing is active
- ✅ Audio levels checked
- ✅ Camera on (if applicable)

**Opening Lines:**
> "Good morning everyone. Thank you for joining today's workshop. I'm [Your Name], Azure Cloud Solution Architect, and for the next 90 minutes, we're going to do something unprecedented together.
>
> We're going to build a production-quality multi-agent AI system from scratch. And you're going to help design it.
>
> This isn't a demo where you watch me code. This is an interactive workshop where we'll interview one of your team members, extract requirements, generate a specification, have AI build the system, and then deploy and test it—all before lunch."

**Energy Level:** 🔥🔥🔥🔥🔥 (MAX)

**Body Language:**
- Stand up (if presenting in person)
- Make eye contact
- Gesture confidently
- Smile

**Transition Cue:**
> "Let me show you what we're up against."

**[NEXT SLIDE]**

---

### [01:00 - 03:00] SLIDE 2: The Challenge

**Clock Check:** ⏱️ 01:00

**Key Message:**
This is about transformation, not just tooling.

**Script:**
> "Let's frame the challenge. We're going to build a spatial anomaly detection pipeline with multiple AI agents coordinating together.
>
> [CLICK] - You'll help design it through structured interviewing
> [CLICK] - We'll turn your requirements into a Product Requirement Prompt
> [CLICK] - GitHub Copilot will implement the entire system
> [CLICK] - And we'll deploy and demo it—all in 90 minutes
>
> This is the promise: From concept to deployment before lunch."

**Audience Scan:**
- Look for nodding
- Make eye contact with John (your interview volunteer)
- Gauge energy in the room

**Pacing Note:**
If running long (>2:30), skip the "unprecedented" intro and jump straight to the promise.

**Transition Cue:**
> "How is this possible? Because we're changing the paradigm."

**[NEXT SLIDE]**

---

### [03:00 - 05:00] SLIDE 3: Traditional vs. AI-Assisted

**Clock Check:** ⏱️ 03:00

**Key Message:**
Speed without sacrificing quality.

**Script:**
> "The old way: [CLICK through timeline] Requirements gathering, weeks of scaffolding, implementation, testing, documentation. Nine weeks minimum for a project like this.
>
> The new way: [CLICK through new timeline] Interview for 15 minutes, generate the spec in 5, let AI build while we teach concepts, demo in an hour. Done.
>
> Here's the critical insight: [PAUSE] AI doesn't replace architecture—it accelerates implementation. You still design, you still make decisions, you still review. But AI removes the friction of boilerplate, scaffolding, and repetitive patterns."

**Engagement Check:**
- Ask: "Show of hands—how many of you spend more than 30% of your time on boilerplate code?"
- Wait for response
- Acknowledge: "That's about to change."

**Timing Warning:** ⚠️
If at 04:30 and not done, cut to: "Enough talk. Let's see the agenda."

**Transition Cue:**
> "Here's exactly how the next 90 minutes will unfold."

**[NEXT SLIDE]**

---

### [04:00 - 05:00] SLIDE 4: Today's Agenda

**Clock Check:** ⏱️ 04:00

**Key Message:**
Set clear expectations so no one is lost.

**Script:**
> "Here's our roadmap—refer back to this if you ever wonder where we are:
>
> [CLICK] Part 1: Design. We'll interview John from your team and extract requirements using MetaPrompt techniques.
>
> [CLICK] Part 2: Build and Teach. We'll kick off the AI build and teach core concepts while it works. We'll check progress 3 times.
>
> [CLICK] Part 3: Demo and Discussion. We'll run the application, walk through code, and map it to your ESRI challenges.
>
> The key: No dead time. While AI builds, we learn. By the time I finish teaching, the app is done."

**Visual Cue:**
- Use pointer or annotate this slide
- Mark "Checkpoint 1", "Checkpoint 2", "Checkpoint 3"

**Audience Prep:**
> "One more thing: This works best if you participate. Ask questions, challenge assumptions, tell me if something doesn't make sense. This is collaborative."

**CRITICAL TRANSITION:**
> "Alright. Time to build something. John, are you ready?"

**[NEXT SECTION - INTERVIEW BEGINS]**

---

### [05:00 - 15:00] METAPROMPT INTERVIEW (LIVE)

**Clock Check:** ⏱️ 05:00

**⚠️ CRITICAL SECTION - This sets up everything**

#### Pre-Interview Setup (30 seconds):

**Action Items:**
- ✅ Switch to whiteboard/shared doc
- ✅ Bring John on camera or to the stage
- ✅ Have someone designated to capture notes

**Introduction:**
> "John, thanks for volunteering. We're going to design a spatial anomaly detection system right now using a technique called MetaPrompt Interviewing.
>
> I'm going to ask you 5 strategic questions. From your answers, we'll create a complete specification that an AI can implement. Ready?"

#### Question 1: Core Problem [2 min]

**Clock Check:** ⏱️ 05:30

**Question:**
> "What's the core problem you're trying to solve? What's not working today?"

**Listen For:**
- Business pain point
- Desired outcome
- Scale/urgency

**Capture:**
```
PROBLEM:
- [Pain point]
- [Current state]
- [Desired state]
```

**Follow-up (if needed):**
- "What happens if this doesn't get fixed?"
- "Who is most impacted by this?"

**Timing Warning:** ⚠️
If hitting 07:30, say: "Perfect, let's move on."

---

#### Question 2: Users & UI [2 min]

**Clock Check:** ⏱️ 07:30

**Question:**
> "Who are the users of this system, and what do they need to see?"

**Listen For:**
- User personas (analysts, security, management)
- Dashboard requirements
- Alert mechanisms

**Capture:**
```
USERS:
- [Persona 1]: needs [X]
- [Persona 2]: needs [Y]

UI NEEDS:
- [Dashboard type]
- [Visualization type]
- [Reporting needs]
```

**Follow-up (if needed):**
- "Walk me through a typical user session"
- "What decisions do they need to make?"

**Timing Warning:** ⚠️
If hitting 09:30, wrap up: "Got it, that's clear."

---

#### Question 3: Data Sources [2 min]

**Clock Check:** ⏱️ 09:30

**Question:**
> "What data sources do we have, and what kind of volume are we talking about?"

**Listen For:**
- GIS data sources
- Real-time vs. batch
- Data volume (# of points, frequency)

**Capture:**
```
DATA:
- Source: [GIS/logs/sensors]
- Volume: [X points/day]
- Format: [JSON/CSV/etc]
- Real-time: [Yes/No]
```

**Follow-up (if needed):**
- "What does one data point look like?"
- "How fresh does the data need to be?"

**Timing Warning:** ⚠️
If hitting 11:30, say: "Excellent, I have what I need."

---

#### Question 4: Event Response [2 min]

**Clock Check:** ⏱️ 11:30

**Question:**
> "When an anomaly is detected, what happens next? Walk me through the workflow."

**Listen For:**
- Alerting mechanisms
- Approval workflows
- Automation opportunities

**Capture:**
```
WORKFLOW:
1. Anomaly detected
2. [Next step]
3. [Next step]
4. [Resolution]
```

**Follow-up (if needed):**
- "Who gets notified?"
- "What's the approval process?"

**Timing Warning:** ⚠️
If hitting 13:30, transition: "Last question."

---

#### Question 5: Success Metrics [2 min]

**Clock Check:** ⏱️ 13:30

**Question:**
> "What does success look like in 90 days? How will you measure this is working?"

**Listen For:**
- Measurable outcomes
- Acceptance criteria
- Performance requirements

**Capture:**
```
SUCCESS CRITERIA:
- [Metric 1]: [Target]
- [Metric 2]: [Target]
- [Metric 3]: [Target]

ACCEPTANCE:
- Must detect [X]% of anomalies
- Response time < [Y] seconds
- False positive rate < [Z]%
```

**Wrap-up:**
> "Perfect, John. This is exactly what we need. Thank you."

**Clock Check:** ⏱️ 15:00 (target)

**⚠️ Timing Recovery:**
- If ahead (< 14:00): Ask clarifying question or elaborate
- If behind (> 15:30): Cut to: "We have enough, let's build."

**Transition:**
> "Everyone see how we extracted structured requirements in 10 minutes? Now watch how we turn this into executable code."

**[NEXT SLIDE]**

---

### [15:00 - 17:00] SLIDE 8: From Interview to PRP

**Clock Check:** ⏱️ 15:00

**Key Message:**
The structure of the PRP is what makes AI execution possible.

**Script:**
> "What we just did with John isn't random. Every question maps to a specific section of a Product Requirement Prompt.
>
> [CLICK - Show mapping]
> Question 1 → Product Goal
> Questions 2-4 → Core Functionality  
> Question 5 → Acceptance Criteria
>
> This structure—this precision—is what allows AI to implement correctly. Without it, you get hallucinations and errors. With it, you get production code."

**Visual Aid:**
- Annotate the slide as you talk
- Draw arrows from questions to sections
- Make the connection explicit

**Transition Cue:**
> "Let me show you the actual PRP we'll use."

**[NEXT SLIDE]**

---

### [17:00 - 18:00] SLIDE 9: The PRP (Actual)

**Clock Check:** ⏱️ 17:00

**⚠️ CRITICAL MOMENT - This is where theory becomes practice**

**Action Items:**
- ✅ Switch to VS Code
- ✅ Open the PRP file you prepared
- ✅ Ensure it's visible and readable

**Script:**
> "This is the actual Product Requirement Prompt we're about to give to GitHub Copilot.
>
> [SCROLL slowly through]
>
> See how John's answers are captured here:
> - His problem statement → Product Goal section
> - The users he mentioned → UI requirements
> - The workflow he described → Agent coordination
>
> [POINT to specific sections]
>
> This is 3 pages of precise specification. Every agent, every data model, every acceptance criterion. Copilot will read this and implement exactly what we specified."

**Don't Read It:**
- Just highlight key sections
- Keep moving
- Build anticipation

**Transition Cue:**
> "Alright. Let's give this to Copilot and watch it build."

**[NEXT SLIDE - but stay in VS Code]**

---

### [18:00 - 20:00] ⚡ BUILD KICKOFF ⚡

**Clock Check:** ⏱️ 18:00

**⚠️⚠️⚠️ ABSOLUTELY CRITICAL MOMENT ⚠️⚠️⚠️**

**This must work smoothly or the entire presentation fails**

#### Step 1: Open Copilot Chat (10 seconds)

**Action:**
- Open Copilot Chat panel in VS Code
- Ensure it's visible on screen
- Test that it's responsive

**Script:**
> "Watch this. I'm opening GitHub Copilot Chat."

---

#### Step 2: Paste the PRP (10 seconds)

**Action:**
- Copy the entire PRP
- Paste into Copilot Chat
- Show it on screen (scroll to show length)

**Script:**
> "Here's our 3-page specification. Everything John told us, structured for AI execution."

---

#### Step 3: Execute (5 seconds)

**Action:**
- Press Enter
- Hold for dramatic effect

**Script:**
> "And... go."

---

#### Step 4: Show Copilot Working (30 seconds)

**Clock Check:** ⏱️ 18:30

**What You Should See:**
- Copilot thinking
- File creation starting
- First files appearing

**Script:**
> "Copilot is reading the PRP. It's planning the project structure. Watch—files are starting to appear.
>
> [POINT to file explorer]
>
> There's the project folder. Agents folder. Data models. It's working."

---

#### Step 5: Set Expectation (45 seconds)

**Clock Check:** ⏱️ 19:15

**⚠️ CRITICAL ANNOUNCEMENT**

**Script:**
> "Here's what's happening: Copilot is now building the entire application. This will take about 10-15 minutes.
>
> [PAUSE - let that land]
>
> But we are not going to sit here and watch paint dry. Instead, I'm going to teach you the core concepts of AI engineering while Copilot works in the background.
>
> We'll check back 3 times to see progress. By the time I finish teaching, the application will be complete.
>
> Sound good?"

---

#### Step 6: Split Screen Setup (15 seconds)

**Clock Check:** ⏱️ 20:00

**Action:**
- Minimize VS Code to left 40% of screen
- Open slides on right 60%
- Ensure both are visible

**Visual Confirmation:**
> "See? Copilot is building [point left]. We're teaching [point right]. No dead time."

**Energy Check:**
- Audience should be energized
- If confused, pause and clarify
- If excited, ride the wave

**Transition Cue:**
> "First concept: Vibe Coding. Let's talk about staying in flow state."

**[NEXT SLIDE]**

---

### [20:00 - 27:00] TEACHING SEGMENT 1: Vibe Coding + Checkpoint 1

**Clock Check:** ⏱️ 20:00

#### [20:00 - 25:00] Vibe Coding Explanation

**SLIDES 11-12: Vibe Coding**

**Key Message:**
AI removes friction, not thinking.

**Script for Slide 11:**
> "Vibe Coding is about staying in flow state. When you're coding, how many times do you get interrupted?
>
> You're writing a function, you realize you need a data model, you switch contexts to define it, you come back, you've lost your train of thought.
>
> With Vibe Coding, AI handles that context switch. You stay focused on the high-value work—the architecture, the business logic, the strategy.
>
> AI handles:
> [CLICK through bullets]
> - Boilerplate
> - Type definitions
> - Error handling
> - Docs
> - Tests
>
> You handle:
> - Architecture
> - Business logic
> - User experience
> - Security review"

**Engagement:**
- Ask: "How much time do you spend on boilerplate?"
- Wait for answers
- Acknowledge: "That time is now freed up."

**Script for Slide 12:**
> "Traditional flow: You're constantly context switching. Think, search docs, write boilerplate, implement logic, debug, document.
>
> Vibe Coding flow: Think, describe intent, review AI output, refine. You stay in creative mode.
>
> This is the productivity unlock. Not working harder—working smarter."

**⏱️ Timing Check: Should be at ~25:00**

---

#### [25:00 - 27:00] 🔍 CHECKPOINT 1

**SLIDE 13: Checkpoint 1 - Project Structure**

**Clock Check:** ⏱️ 25:00

**⚠️ CRITICAL: This is your first "proof point"**

**Action Items:**
- ✅ Maximize VS Code
- ✅ Show file tree
- ✅ Open one agent file

**Script:**
> "Let's check on Copilot. It's been 5 minutes of build time.
>
> [SHOW FILE TREE]
>
> Look at this. We have the entire project structure:
> - .github folder with CI/CD workflows
> - docs folder with architecture decisions
> - src folder with agents, models, utils
> - tests folder
> - All following GitHub Spec Kit standards
>
> [OPEN ml_pipeline_agent.py]
>
> And look at the code quality. Docstrings. Type hints. Error handling. This isn't prototype code—this is production quality.
>
> [SCROLL through file]
>
> Five minutes ago, we had nothing. Now we have a complete project structure with code being written."

**What You Should See:**
- ✅ Complete folder structure
- ✅ Agent files with partial code
- ✅ Data models defined
- ⏳ UI files starting

**If Something's Wrong:**
- Don't panic
- Say: "Looks like it's still working on [X], let's give it a minute"
- Continue to next slide
- Check again in 2 minutes

**Energy Moment:**
- This should be exciting
- Let the audience react
- Don't rush through

**Transition Back:**
> "See the quality? That's Spec-Driven Development at work. Let me explain."

**[MINIMIZE VS CODE - BACK TO SLIDES]**

**⏱️ Target: Back to slides by 27:00**

---

### [27:00 - 37:00] TEACHING SEGMENT 2: Spec-Driven Dev + Checkpoint 2

**Clock Check:** ⏱️ 27:00

#### [27:00 - 35:00] Spec-Driven Development

**SLIDES 14-15: Spec-Driven Development**

**Key Message:**
Specification becomes executable.

**Script for Slide 14:**
> "Traditional development is code-first: You write code, add comments later, update docs eventually, hope tests cover it.
>
> Problem: Docs fall out of sync with code. New developers struggle. Tribal knowledge accumulates.
>
> Spec-Driven Development flips this: You write the specification first—the PRP. AI generates code from that spec. Documentation is auto-generated. Tests align to the spec.
>
> The specification becomes the source of truth. It never drifts because the code is generated from it."

**Engagement:**
- Ask: "How many have inherited code with outdated docs?"
- See hands
- "That problem goes away."

**Script for Slide 15:**
> "Here's the anatomy of a good PRP.
>
> [CLICK through sections]
>
> 1. Product Goal - Clear, measurable
> 2. Core Functionality - Agents, data, workflows
> 3. Acceptance Criteria - How we know it works
> 4. Technical Constraints - Stack, patterns, limits
> 5. Documentation Standards - Spec Kit compliance
>
> This structure—this precision—is why Copilot can build production code. It has everything it needs."

**Reference Back:**
> "Remember the PRP we gave Copilot? It had all of these sections. That's why it's building correctly right now."

**⏱️ Timing Check: Should be at ~35:00**

---

#### [35:00 - 37:00] 🔍 CHECKPOINT 2

**SLIDE 16: Checkpoint 2 - Agents Built**

**Clock Check:** ⏱️ 35:00

**⚠️ MAJOR REVEAL MOMENT**

**Action Items:**
- ✅ Maximize VS Code
- ✅ Show all 4 agent files
- ✅ Open ml_pipeline_agent.py fully
- ✅ Scroll through implementation

**Script:**
> "Time for our second checkpoint. 15 minutes of build time now.
>
> [SHOW FILE TREE]
>
> All four agents are now implemented:
> - Orchestrator - coordinating the workflow
> - ML Pipeline - anomaly detection with Isolation Forest
> - Security - risk validation
> - Reporting - insights generation
>
> [OPEN ml_pipeline_agent.py]
>
> Look at this implementation:
>
> [SCROLL through, point out:]
> - Complete Isolation Forest integration
> - Pydantic models for type safety
> - Tool decoration for Microsoft Agent Framework
> - Error handling throughout
> - Comprehensive docstrings
>
> [SHOW execute method]
>
> This is the main execution method. It loads data, runs the ML model, calculates confidence scores, returns structured results.
>
> This would normally take a senior developer 2-3 days to write and test. Copilot did it in 15 minutes."

**What You Should See:**
- ✅ All 4 agent files complete (or nearly complete)
- ✅ Pydantic models defined
- ✅ UI files appearing
- ⏳ Tests being generated

**Audience Moment:**
- Let this land
- Watch for reactions
- Some will be skeptical - acknowledge it
- "I know it seems too good to be true. We'll test it live in a moment."

**Transition Back:**
> "This is impressive, but it gets better. Let me show you the patterns it's using."

**[MINIMIZE VS CODE - BACK TO SLIDES]**

**⏱️ Target: Back to slides by 37:00**

---

### [37:00 - 50:00] TEACHING SEGMENT 3: Key Capabilities + Checkpoint 3

**Clock Check:** ⏱️ 37:00

#### [37:00 - 47:00] Key Capabilities

**SLIDES 17-19: Microsoft Agent Framework + Context Engineering + Mnemonic**

**Key Message:**
Understanding the patterns makes you a better architect.

**Script for Slide 17: Microsoft Agent Framework:**
> "Let's talk about the patterns Copilot is using. Microsoft Agent Framework provides structure for building intelligent agents.
>
> [CLICK through components]
>
> An agent is a system that perceives its environment, makes decisions, takes actions, and learns.
>
> The framework provides:
> - Base agent class with tool registration
> - Tool decoration for capabilities
> - Structured outputs with Pydantic
> - Session state management
>
> Copilot is implementing all of these patterns in the code it's writing right now."

**Script for Slide 18: Context Engineering:**
> "Context Engineering is how we make agents smart.
>
> An agent without context is just a function. An agent with context is intelligent.
>
> [CLICK through techniques]
>
> - Session Memory: Track what happened
> - Embeddings: Find relevant information
> - Metadata: Categorize and filter
> - Prompts: Guide behavior
>
> In our system, the Orchestrator maintains session state. Each agent knows its role. Results pass between agents with full context. This is what enables coordination."

**Script for Slide 19: Mnemonic:**
> "Here's a framework to remember: THE FOX CAN DANCE CALMLY.
>
> I won't go through all 23 points, but key ones for today:
>
> [HIGHLIGHT 5-6]
> - Tools: Each agent has clear tools
> - Frameworks: We use Microsoft Agent Framework
> - Observability: Logging at every step
> - Context: Right info at right time
> - Autonomy: Agents make decisions
> - Network: Agents coordinate
>
> These patterns are being implemented right now by Copilot."

**⏱️ Timing Check: Should be at ~47:00**

---

#### [47:00 - 50:00] 🔍 CHECKPOINT 3 - FINAL

**SLIDE 20: Checkpoint 3 - Complete System**

**Clock Check:** ⏱️ 47:00

**⚠️⚠️⚠️ CLIMACTIC MOMENT ⚠️⚠️⚠️**

**This is the big reveal**

**Action Items:**
- ✅ Maximize VS Code
- ✅ Show complete file tree
- ✅ Show README
- ✅ Show documentation
- ✅ Show UI files

**Script:**
> "Final checkpoint. 27 minutes of build time. It should be done.
>
> [SHOW FILE TREE - COMPLETE]
>
> Look at this.
>
> [SLOWLY SCROLL THROUGH FOLDERS]
>
> - All agents: Complete
> - All models: Complete
> - All utils: Complete
> - UI with 4 tabs: Complete
> - Tests: Complete
> - Documentation: Complete
>
> [OPEN README.md]
>
> Auto-generated README with:
> - Architecture overview
> - Installation instructions
> - Usage guide
> - API documentation
>
> [OPEN docs/architecture.md]
>
> Architecture documentation with diagrams.
>
> [OPEN docs/adr/]
>
> Architecture Decision Records explaining why we chose each approach.
>
> [OPEN tests/]
>
> Complete test suite.
>
> [PAUSE]
>
> 47 minutes ago, we interviewed John. We had nothing.
>
> Now we have a complete, production-ready, multi-agent AI system with:
> - 4 specialized agents
> - Full UI with 4 tabs
> - Tests
> - Documentation
> - CI/CD pipelines
> - All following GitHub Spec Kit standards
>
> This is what Spec-Driven Development with AI can do.
>
> [LET THIS LAND]
>
> Let's walk through the code."

**What You Should See:**
- ✅ EVERYTHING complete
- ✅ No errors in terminal
- ✅ All files generated
- ✅ Quality looks good

**If Not Complete:**
- Say: "It's 95% done, let me show you what we have"
- Proceed with walkthrough
- It will finish during next section

**Energy Moment:**
- This should be WOW
- Let audience react
- Some may want to interrupt with questions
- Acknowledge: "Hold those questions - let's see it run"

**⏱️ Target: 50:00**

---

### [50:00 - 55:00] CODE WALKTHROUGH

**Clock Check:** ⏱️ 50:00

**SLIDES 21-25: Code Walkthrough**

**⚠️ Stay in VS Code for this - no slides needed**

**Pacing:** 1 minute per topic, keep moving

#### [50:00 - 51:00] Project Structure

**Script:**
> "Quick code tour. 5 minutes.
>
> [SHOW FILE TREE]
>
> Project structure follows Spec Kit:
> - .github for CI/CD
> - docs for architecture
> - src for source code
> - tests for testing
>
> This is production layout from day one."

---

#### [51:00 - 52:00] Orchestrator Agent

**Open: src/agents/orchestrator_agent.py**

**Script:**
> "Orchestrator coordinates everything.
>
> [SHOW __init__ method]
>
> It initializes all child agents.
>
> [SHOW execute method]
>
> Execute method:
> 1. Load data
> 2. Call ML Agent
> 3. Call Security Agent
> 4. Call Reporting Agent
> 5. Return results
>
> Notice the @tool decorators - that's Microsoft Agent Framework."

---

#### [52:00 - 53:00] Data Models

**Open: src/models/spatial_data.py**

**Script:**
> "Pydantic models provide type safety.
>
> [SHOW SpatialDataPoint]
>
> Each data point has validation:
> - Latitude between -90 and 90
> - Longitude between -180 and 180
> - Value must be positive
>
> Runtime validation prevents errors."

---

#### [53:00 - 54:00] UI Components

**Open: src/ui/app.py**

**Script:**
> "Streamlit UI with 4 tabs.
>
> [SHOW tab structure]
>
> Dashboard, Results, Agent Monitor, SRE Dashboard.
>
> [OPEN components/dashboard.py]
>
> Run analysis button kicks off workflow.
> Progress tracking.
> Real-time updates."

---

#### [54:00 - 55:00] Documentation

**Open: docs/api.md**

**Script:**
> "Auto-generated API documentation.
>
> [SCROLL through]
>
> Every agent, every method, every parameter documented.
>
> This was generated from the code. It never goes out of sync."

**Transition:**
> "Alright. Enough looking at code. Let's run this thing."

**⏱️ Target: 55:00**

---

### [55:00 - 58:00] DEMO SETUP

**Clock Check:** ⏱️ 55:00

**SLIDE 26: Demo Time!**

**⚠️ INSTALLATION HAPPENS HERE**

**Terminal Actions:**

```bash
# Should take 2-3 minutes total
pip install -r requirements.txt           # 1-2 min
python -m src.utils.data_generator        # 30 sec
streamlit run src/ui/app.py               # 30 sec
```

**Script While Installing:**
> "Let's install and launch.
>
> [RUN: pip install]
>
> This is installing all dependencies. While that runs, let me explain what we're about to see.
>
> The application has 4 tabs:
> 1. Dashboard - where you run analysis
> 2. Results - map visualization and findings
> 3. Agent Monitor - execution traces
> 4. SRE Dashboard - system metrics
>
> [RUN: python -m src.utils.data_generator]
>
> Generating mock GIS data. 1000 coordinates with ~10% anomalies injected.
>
> [RUN: streamlit run]
>
> Launching the web server. Should open in your browser automatically."

**Expected Result:**
- Browser opens to localhost:8501
- Streamlit app loads
- No errors

**If Browser Doesn't Auto-Open:**
- Say: "Let me open it manually"
- Navigate to localhost:8501
- Continue

**⏱️ Target: 58:00 - App loaded and ready**

---

### [58:00 - 75:00] LIVE DEMO

**Clock Check:** ⏱️ 58:00

**⚠️⚠️⚠️ THIS IS THE MOMENT ⚠️⚠️⚠️**

**No slides - pure application demo**

#### [58:00 - 61:00] Tab 1: Dashboard (3 min)

**Script:**
> "This is the control panel. Clean interface. One button.
>
> [HOVER over button]
>
> 'Run Spatial Analysis' - this kicks off the entire multi-agent workflow.
>
> When I click this, here's what will happen:
> 1. Orchestrator loads 1000 GIS data points
> 2. ML Agent runs anomaly detection
> 3. Security Agent validates risks
> 4. Reporting Agent generates insights
>
> The entire workflow, coordinated by agents we designed 50 minutes ago.
>
> Ready?
>
> [CLICK RUN ANALYSIS]
>
> Watch the progress.
>
> [NARRATE AS IT RUNS]
>
> 'Loading spatial data...'
> 'ML Pipeline Agent detecting anomalies...'
> 'Security Agent validating risks...'
> 'Reporting Agent generating insights...'
>
> [PROGRESS COMPLETES]
>
> Done. 7 seconds for 1000 data points.
>
> Let's see what it found."

**⏱️ Should be at ~61:00**

---

#### [61:00 - 66:00] Tab 2: Results (5 min)

**Script:**
> "[CLICK Results tab]
>
> Executive summary first.
>
> [POINT to metrics]
>
> - 97 anomalies detected
> - System health: WARNING (because we have high-risk issues)
> - 23 high-risk anomalies
> - 45 medium-risk
>
> [SCROLL to risk breakdown chart]
>
> Risk distribution visualized.
>
> [SCROLL to top concerns]
>
> Top concerns:
> - [READ the first concern]
> - [READ the second concern]
>
> These are the highest-confidence, highest-risk anomalies the Security Agent flagged.
>
> [SCROLL to recommendations]
>
> Recommendations from the Reporting Agent:
> - [READ one recommendation]
>
> Actionable, specific guidance.
>
> Now the map.
>
> [SCROLL to map]
>
> This is our spatial visualization. Each point is a GIS coordinate.
>
> [POINT to colors]
>
> Red: High risk
> Orange: Medium risk
> Green: Low risk
>
> [ZOOM in on a cluster]
>
> Look at this area - concentration of red points. These are the restricted zone violations John was concerned about.
>
> [CLICK on a point]
>
> Tooltip shows details:
> - Coordinates
> - Confidence score
> - Risk level
> - Reason: 'Unauthorized activity in restricted zone'
>
> [SCROLL to anomaly table]
>
> Every anomaly listed with details. Sortable by confidence, risk, location.
>
> [SCROLL to security alerts]
>
> Security alerts:
> - [READ a critical alert]
>
> This is what John asked for - immediate visibility into security issues.
>
> Questions so far?"

**Pause for 1-2 questions if offered**

**⏱️ Should be at ~66:00**

---

#### [66:00 - 70:00] Tab 3: Agent Monitor (4 min)

**Script:**
> "[CLICK Agent Monitor tab]
>
> This is the transparency layer. See exactly what the agents did.
>
> [POINT to execution flow]
>
> Execution flow:
> 1. Orchestrator initialized
> 2. ML Pipeline ran - detected 97 anomalies in 245ms
> 3. Security validated - classified risks in 15ms
> 4. Reporting generated - insights in 8ms
>
> Total pipeline: 268 milliseconds.
>
> [SCROLL to activity logs]
>
> Every action logged:
> - Timestamp
> - Agent name
> - Action taken
> - Metadata
>
> [CLICK to expand a log entry]
>
> See the detail? This is what the agent did, what data it processed, what it returned.
>
> [SCROLL to performance metrics]
>
> Performance breakdown:
> - ML Pipeline: 245ms (90% of time)
> - Security: 15ms
> - Reporting: 8ms
>
> Most time in ML as expected - that's where the computation happens.
>
> This is GitHub Agent HQ in action - full visibility into agent decision-making."

**⏱️ Should be at ~70:00**

---

#### [70:00 - 73:00] Tab 4: SRE Dashboard (3 min)

**Script:**
> "[CLICK SRE Dashboard tab]
>
> System Reliability Engineering view.
>
> [POINT to health status]
>
> System health: WARNING (we have high-risk items to address)
> Uptime: 100%
> Success rate: 100%
> Response time: 268ms
>
> [SCROLL to metrics]
>
> Request metrics:
> - 1 request completed
> - 1000 data points processed
> - 97 anomalies detected
>
> [SCROLL to latency chart]
>
> Latency breakdown by component.
>
> [SCROLL to error tracking]
>
> No errors - clean execution.
>
> This addresses ESRI's observability needs. You can see exactly how the system is performing."

**⏱️ Should be at ~73:00**

---

#### [73:00 - 75:00] Quick Code Dive (2 min)

**Script:**
> "Let me show you one more thing.
>
> [SWITCH to VS Code]
> [OPEN orchestrator_agent.py]
> [GO TO execute method]
>
> This is the method that just ran.
>
> [TRACE through code]
>
> Line 42: Load data - that's what took 20ms
> Line 48: ml_agent.execute() - 245ms
> Line 53: security_agent.execute() - 15ms
> Line 58: reporting_agent.execute() - 8ms
> Line 63: Return results
>
> That's it. Clean, readable, production code.
>
> Written by AI from the PRP we created an hour ago."

**⏱️ Target: 75:00**

---

### [75:00 - 85:00] ESRI APPLICATION

**Clock Check:** ⏱️ 75:00

**SLIDES 31-33: ESRI Challenges + Discussion**

#### [75:00 - 77:00] Mapping to Challenges

**Script:**
> "Let's connect this back to ESRI's specific challenges.
>
> [CLICK Slide 31]
>
> Challenge 1: Security - AWS key compromise
> Solution: Managed Identity pattern in our code - no credentials stored
>
> [SWITCH to VS Code briefly, show]
>
> Challenge 2: Architectural complexity
> Solution: Clean agent separation, single responsibility
>
> [SHOW agent files]
>
> Challenge 3: ML pipeline for UE log analysis
> Solution: Same pattern works for any anomaly detection
>
> [POINT to ML Pipeline Agent]
>
> Challenge 4: Azure migration
> Solution: This architecture is Azure-native ready
>
> [BACK TO SLIDES]"

---

#### [77:00 - 79:00] Azure Integration

**SLIDE 32: Azure Integration Points**

**Script:**
> "Here's the migration path.
>
> Today (demo): Local ML, mock data, Streamlit
>
> Production (ESRI): 
> [CLICK through]
> - Azure OpenAI for advanced ML
> - Cosmos DB for spatial data
> - App Service for hosting
> - Monitor for observability
> - Key Vault for secrets
> - API Management for gateway
>
> Migration timeline:
> Week 1: Deploy to Azure Container Apps
> Week 2: Real GIS data integration
> Week 3: Azure OpenAI integration
> Week 4: Authentication with Azure AD
>
> Incremental, low-risk migration."

---

#### [79:00 - 85:00] Open Discussion

**SLIDE 33: Discussion Questions**

**Script:**
> "I want to hear from you. Let's discuss:
>
> 1. What ESRI workflows could benefit from this?
> 2. What data sources would you integrate first?
> 3. What concerns do you have?
> 4. What's your biggest development bottleneck?
> 5. How would this change your team's workflow?"

**⚠️ FACILITATION:**
- Take 2-3 questions
- Keep answers focused
- Don't let one person dominate
- Watch the clock
- At 84:00, cut off: "Last question, then wrap-up"

**⏱️ Must end by 85:00**

---

### [85:00 - 90:00] WRAP-UP

**Clock Check:** ⏱️ 85:00

#### [85:00 - 87:00] What We Accomplished

**SLIDE 34: What We Accomplished Today**

**Script:**
> "Let's recap what we did in 90 minutes.
>
> [CLICK through timeline]
>
> 0-15 min: Interviewed John, extracted requirements
> 15-20 min: Generated PRP specification
> 20-50 min: AI built system while we learned
> 50-75 min: Deployed and validated application
> 75-85 min: Mapped to your challenges
>
> Total human effort: 30 minutes of active work
> AI contribution: Complete production system
>
> What normally takes 2-3 weeks, we did before lunch."

---

#### [87:00 - 88:00] The Power of PRPs

**SLIDE 35: The Power of PRPs**

**Script:**
> "This approach works because of structured specification.
>
> Traditional: Code drifts from docs, patterns inconsistent
> PRP-Driven: Spec is source of truth, AI implements consistently
>
> This is reproducible. You can do this with your team."

---

#### [88:00 - 90:00] Next Steps

**SLIDE 36: Next Steps for ESRI**

**Script:**
> "Your action plan:
>
> This week:
> - You get all materials (PRP template, code, slides)
> - Identify a pilot project
>
> Next 30 days:
> - Schedule ADS with my team
> - Build your first agent
>
> 90 days:
> - Production system live
> - Delivering business value
>
> Who wants to schedule an ADS?"

**⚠️ CLOSE FOR COMMITMENT**

**[Show calendar/contact slide]**

**⏱️ At 90:00 - DONE**

---

## POST-PRESENTATION

### Immediate Actions (Next 5 minutes):

1. **Thank everyone**
2. **Take questions** (if any remain)
3. **Exchange contact info** with interested parties
4. **Schedule follow-ups**
5. **Get feedback**

### Within 24 Hours:

1. **Send follow-up email** with:
   - GitHub repo link
   - Presentation slides
   - Contact info
   - Calendar link for ADS

2. **Upload recording** (if recorded)

3. **Document lessons learned**

4. **Update materials** based on feedback

---

## EMERGENCY PROCEDURES

### If Build Fails Completely:

**DON'T PANIC**

**Script:**
> "Interesting - we hit a network timeout. This is actually a great teaching moment.
>
> In production, you'd have:
> - Retry logic
> - Error monitoring
> - Fallback strategies
>
> For today, let me show you a completed version I prepared earlier - just like a cooking show."

**Action:**
- Switch to backup demo folder
- Continue with demo as planned
- Discuss resilience during Q&A

### If Running Long:

**Cut these sections (in order):**

1. Slide 19: Mnemonic (save 3-4 min)
2. Code Walkthrough: Data Models (save 1 min)
3. Tab 4: SRE Dashboard (save 2 min)
4. Discussion (shorten to 1-2 questions, save 4 min)

**This recovers up to 10 minutes**

### If Running Short:

**Add these sections:**

1. Deeper code walkthrough
2. More questions
3. Show Spec Kit features in detail
4. Demonstrate editing an agent live

---

## SUCCESS METRICS

### Did It Work?

✅ **Technical Success:**
- Build completed successfully
- Demo ran without errors
- All features demonstrated
- Questions answered well

✅ **Engagement Success:**
- No one checked phone
- Questions were substantive
- Energy was high throughout
- Asked to schedule follow-up

✅ **Business Success:**
- ESRI team sees value
- ADS scheduled
- Materials requested
- Positive feedback

---

## CONFIDENCE BUILDERS

### Pre-Presentation Mantras:

- "I've done this before"
- "The system works"
- "I know this material cold"
- "The audience wants me to succeed"

### During Presentation:

- Take deep breaths
- Make eye contact
- Slow down if nervous
- Water is your friend
- Pausing is powerful

### If Something Goes Wrong:

- Acknowledge it
- Frame as learning
- Show resilience
- Move forward

---

## FINAL CHECKLIST

**T-5 Minutes:**
- [ ] Timer started
- [ ] Screen sharing active
- [ ] Audio tested
- [ ] VS Code ready
- [ ] PRP file ready
- [ ] Backup demo tested
- [ ] Water nearby
- [ ] Energy HIGH

**Let's do this! 🚀**

---

