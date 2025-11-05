# Run of Show: 90-Minute AI Engineering Workshop

**Format:** Build-While-You-Teach Interactive Workshop  
**Total Duration:** 90 minutes  
**Demo Application:** Spatial Anomaly Detection Pipeline

---

## 🎯 Workshop Overview

This workshop uses an interleaved format where GitHub Copilot builds the application **while** you teach concepts, eliminating dead time and maintaining constant engagement.

### Key Innovation
Instead of "lecture → wait → demo", we do: "interview → build + teach + checkpoint → demo"

---

## ⏱️ Minute-by-Minute Breakdown

### [00:00-00:05] Opening: The Challenge (5 min)

**Format:** High-energy opening  
**Energy Level:** 🔥🔥🔥 HIGH

#### Script
> "Welcome everyone! In the next 90 minutes, you're going to watch us build a production-quality multi-agent AI system from scratch. But here's the twist - *you're* going to help design it.
>
> We'll use MetaPrompt Interviewing to extract requirements from your team, transform that into a Product Requirement Prompt, and then GitHub Copilot will build the entire application while we discuss AI engineering principles.
>
> By the end, you'll have a working demo AND understand exactly how to replicate this process."

#### Slides
- **Slide 1:** Title slide
  - "Building Multi-Agent AI Systems Live"
  - "From Interview to Deployment in 90 Minutes"

- **Slide 2:** Traditional vs. AI-Assisted Development
  ```
  Traditional Development          AI-Assisted Development
  ├─ Requirements (1 week)        ├─ MetaPrompt Interview (10 min)
  ├─ Architecture (3 days)        ├─ Generate PRP (5 min)
  ├─ Implementation (2 weeks)     ├─ Copilot Builds (15 min)
  ├─ Testing (1 week)            ├─ Review & Test (5 min)
  └─ Documentation (2 days)       └─ Auto-generated docs
  
  Total: 4-5 weeks                Total: 35 minutes
  ```

#### Actions
- Open with energy
- Make eye contact with audience
- Set expectations for interactivity

#### Transition
> "Let's start by designing this system together. I need a volunteer from the ESRI team."

---

### [00:05-00:15] Live MetaPrompt Interview (10 min)

**Format:** Interactive interview with stakeholder  
**Energy Level:** 🔥🔥 MEDIUM-HIGH  
**Volunteer:** Pre-identified team member (John or technical lead)

#### Setup
- Bring volunteer on camera or have them sit with you
- Share screen showing notes document

#### The 5 Strategic Questions

**Question 1: Core Problem (2 min)**
> "John, you mentioned ESRI needs better spatial anomaly detection. Tell me about the problem you're trying to solve."

**Listen for:**
- Business impact (security breaches, compliance issues)
- Current pain points (manual review, false positives)
- Stakeholder concerns

**Capture:**
- Write down key phrases verbatim
- Note emotional language ("frustrating", "critical", "urgent")

**Question 2: Users & Needs (2 min)**
> "Who will use this system, and what do they need to see when they open it?"

**Listen for:**
- User roles (security analysts, operations, executives)
- Interface preferences (dashboards, alerts, reports)
- Decision-making workflows

**Capture:**
- User personas
- UI requirements
- Priority features

**Question 3: Data Sources (2 min)**
> "What data sources do we have, and what kind of volume are we dealing with?"

**Listen for:**
- Data types (GIS coordinates, sensor readings, logs)
- Volume (records/hour, storage size)
- Real-time vs. batch processing

**Capture:**
- Data pipeline requirements
- Performance targets
- Integration points

**Question 4: Anomaly Response (2 min)**
> "When the system detects an anomaly, what should happen next?"

**Listen for:**
- Alert mechanisms (email, SMS, dashboard)
- Escalation workflows
- Human-in-the-loop requirements

**Capture:**
- Agent orchestration needs
- Business logic
- Integration points

**Question 5: Success Criteria (2 min)**
> "What does success look like in 90 days? How will you measure this system's effectiveness?"

**Listen for:**
- Quantifiable metrics (% reduction in false positives)
- Qualitative goals (faster response time)
- Stakeholder satisfaction criteria

**Capture:**
- Acceptance criteria
- Test scenarios
- ROI expectations

#### Visual Aid
Have someone (or split screen) typing key points into a visible document:

```
REQUIREMENTS CAPTURED:
✓ Business Goal: Reduce security incident response time
✓ Users: Security analysts, ops team, executives
✓ Data: GIS coordinates, sensor readings, ~10K/day
✓ Response: Automated alerts + escalation workflow
✓ Success: 80% reduction in false positives within 90 days
```

#### Transition
> "Perfect! This gives us everything we need. Watch how quickly we can turn this into a complete specification."

---

### [00:15-00:20] Generate PRP & Kick Off Build (5 min)

**Format:** Live demonstration  
**Energy Level:** 🔥🔥🔥 HIGH (Exciting moment!)

#### Part 1: Show the PRP (2 min)

**Screen Share:** VS Code with PRP document open

**Script:**
> "Here's what I've done - I've taken everything John told us and transformed it into a Product Requirement Prompt. This is a structured specification that Copilot can execute."

**Walk through PRP sections (30 seconds each):**

1. **Product Goal**
   > "Here's John's business goal - reduce security incident response time"

2. **Agent Architecture**
   > "Based on what you said, I've designed 4 agents:
   > - ML Pipeline Agent for anomaly detection
   > - Security Agent for risk validation
   > - Reporting Agent for executive summaries
   > - Orchestrator to coordinate everything"

3. **Acceptance Criteria**
   > "And here are your success metrics - 80% reduction in false positives"

4. **Technology Stack**
   > "We're using Microsoft Agent Framework, GitHub Spec Kit, and Streamlit for the UI"

#### Part 2: Feed to Copilot (3 min)

**Actions:**
1. Open GitHub Copilot Chat in VS Code
2. Paste the entire PRP
3. Add instruction:
   ```
   Build this complete application following the PRP specifications.
   Use GitHub Spec Kit conventions for all structure and documentation.
   ```
4. Hit Enter

**Show:**
- Copilot starts generating response
- First few files being created
- Progress indicator

**CRITICAL ANNOUNCEMENT:**

> "Copilot is now building the entire application. This will take 10-15 minutes.
>
> But we're NOT going to sit here and watch. Instead, I'm going to teach you the AI engineering concepts that make this possible, and we'll check back periodically to see Copilot's progress.
>
> Think of this like baking - we've put the ingredients in the oven, now let's prepare the rest of the meal while it bakes."

#### Screen Setup
Split your presentation screen:
```
┌─────────────────────────────────────┐
│  LEFT (40%)        │  RIGHT (60%)   │
│  ────────────      │  ────────────  │
│                    │                │
│  VS Code           │  Presentation  │
│  (Copilot          │  Slides        │
│   building,        │                │
│   minimized)       │  Currently     │
│                    │  showing       │
│                    │                │
└─────────────────────────────────────┘
```

---

### [00:20-00:50] Teach While Building (30 min)

**Format:** 3 Teaching Segments with 3 Code Checkpoints  
**Goal:** Keep audience engaged while Copilot works

---

#### SEGMENT 1: Vibe Coding [00:20-00:27 = 7 min]

**Energy Level:** 🔥🔥 MEDIUM

**Slide 3:** What is Vibe Coding?

**Content:**
```
VIBE CODING: Flow-State Development

Traditional Development:
- Write boilerplate → Test → Debug → Document
- Context switching kills flow
- 60% time on repetitive tasks

Vibe Coding with AI:
- Stay in flow state
- AI handles: imports, error handling, tests, docs
- Focus on: logic, architecture, creative problem-solving

Key Principle: Your brain is for thinking, not typing
```

**Slide 4:** The Flow State Triangle

**Content:**
```
         ┌─────────────┐
         │   CREATIVE  │
         │   THINKING  │
         └──────┬──────┘
                │
        ┌───────┴───────┐
        │               │
   ┌────▼────┐    ┌────▼────┐
   │   AI    │    │  HUMAN  │
   │ HANDLES │◄───┤ REVIEWS │
   │         │    │         │
   └─────────┘    └─────────┘
   
   AI: Boilerplate, patterns, docs
   Human: Logic, decisions, architecture
```

**Slide 5:** Vibe Coding in Action

**Examples:**
- **Before:** "Write a function to parse CSV, handle errors, log results, write tests"
- **After:** "Parse user data CSV" ← AI generates complete implementation

**Talking Points:**
- "This isn't about replacing engineers"
- "It's about removing cognitive overhead"
- "You stay in the zone, AI handles the boring parts"

#### 🔍 CHECKPOINT 1 [~00:25 mark]

**Announcement:**
> "Let's check on Copilot. It should have created the project structure by now."

**Actions:**
1. Switch to VS Code
2. Show the generated folder structure
3. Expand a few directories

**Show (30 seconds):**
```
spatial-anomaly-detection/
├── .github/
│   └── workflows/        ← CI/CD ready
├── docs/
│   └── adr/             ← Architecture decisions
├── src/
│   ├── agents/          ← 4 agent files
│   ├── models/          ← Pydantic models
│   ├── ui/              ← Streamlit app
│   └── utils/
├── tests/
├── README.md
└── requirements.txt
```

**Key Point:**
> "Look - in 5 minutes, Copilot has created a GitHub Spec Kit compliant structure. Notice the .github/workflows folder - that's CI/CD pipelines already configured. The docs/adr folder - those are Architecture Decision Records. This is production-quality scaffolding."

**Open one agent file (30 seconds):**
```python
# Show ml_pipeline_agent.py (partially completed)
"""
ML Pipeline Agent for spatial anomaly detection.

This agent uses Isolation Forest to detect anomalies...
"""

from .base_agent import BaseAgent, tool
# ... partially complete
```

**Key Point:**
> "See the docstrings? The type hints? The proper imports? This isn't hack code - this is production quality."

**Return to slides**

---

#### SEGMENT 2: Spec-Driven Development [00:27-00:37 = 10 min]

**Energy Level:** 🔥 MEDIUM

**Slide 6:** Traditional Code-First vs. Spec-First

**Content:**
```
CODE-FIRST (Traditional)
1. Read requirements (vague)
2. Start coding
3. Realize requirements unclear
4. Ask questions
5. Refactor code
6. Write docs (if time)
Result: Drift between intent and implementation

SPEC-FIRST (AI-Assisted)
1. Write complete spec (PRP)
2. Validate spec with stakeholders
3. AI generates implementation
4. Code matches spec exactly
5. Auto-generated docs
Result: Perfect alignment
```

**Slide 7:** PRP Structure Walkthrough

**Content:**
```
PRODUCT REQUIREMENT PROMPT (PRP)

1. Product Goal
   - Why we're building this
   - Success criteria

2. Core Functionality
   - Features in detail
   - User workflows

3. Technical Requirements
   - Architecture
   - Technology stack
   - Integration points

4. Acceptance Criteria
   - Testable requirements
   - Performance targets

5. Test Scenarios
   - Happy path
   - Edge cases
   - Error handling

6. Non-Functional Requirements
   - Security, performance, scalability

7. Out of Scope
   - What we're NOT building (critical!)
```

**Slide 8:** Benefits of Spec-Driven Development

**Benefits:**
- ✅ **Consistency:** Every build matches spec exactly
- ✅ **Collaboration:** Non-technical stakeholders can validate specs
- ✅ **Documentation:** Specs become living documentation
- ✅ **Iteration:** Change spec, regenerate code
- ✅ **Onboarding:** New team members read spec first
- ✅ **Quality:** AI follows best practices embedded in spec

**Slide 9:** Live PRP Annotation

**Action:** Share screen showing the PRP you used

**Annotate while talking:**
```
[PRODUCT GOAL]
↓
"This came from John's answer about reducing response time"

[AGENT ARCHITECTURE]
↓
"Notice how we translated his workflow into 4 agents"

[ACCEPTANCE CRITERIA]
↓
"His 80% false positive reduction is right here"
```

**Talking Point:**
> "This PRP is what Copilot is reading RIGHT NOW as it builds. Every decision it makes traces back to something in this specification."

#### 🔍 CHECKPOINT 2 [~00:35 mark]

**Announcement:**
> "Copilot should be working on the agents now. Let's see the progress."

**Actions:**
1. Switch to VS Code
2. Show the 4 agent files (now mostly complete)
3. Open `ml_pipeline_agent.py`
4. Scroll through the code

**Show (45 seconds):**

```python
class MLPipelineAgent(BaseAgent):
    """
    Agent responsible for ML-based anomaly detection.
    
    Uses Isolation Forest algorithm...
    """
    
    def __init__(self, agent_id: str = "ml_pipeline_agent"):
        super().__init__(agent_id)
        self.model = IsolationForest(...)
    
    @tool(name="detect_anomalies", 
          description="Detect spatial anomalies...")
    def detect_anomalies(self, data_points):
        # ... complete implementation
```

**Key Points:**
> "This entire ML Pipeline Agent - Isolation Forest implementation, Pydantic models for input/output, error handling, logging - all generated from our PRP.
>
> Notice the @tool decorator? That's Microsoft Agent Framework pattern. Copilot knows to use it because we specified it in the PRP."

**Open UI file (30 seconds):**
```python
# Show ui/app.py starting to appear
import streamlit as st
from src.agents.orchestrator_agent import Orchestrator...

st.set_page_config(
    page_title="Spatial Anomaly Detection Pipeline"
)
# ... dashboard components
```

**Key Point:**
> "The UI is taking shape too. Four tabs like we specified - Dashboard, Results, Agent Monitor, and SRE Dashboard."

**Return to slides**

---

#### SEGMENT 3: Key Capabilities Deep Dive [00:37-00:50 = 13 min]

**Energy Level:** 🔥🔥 MEDIUM-HIGH

**Slide 10:** Microsoft Agent Framework Patterns

**Content:**
```
AGENT FRAMEWORK ARCHITECTURE

Base Agent Class
├── Tool Registration
│   └── @tool decorator
├── Session Management
│   └── State persistence
├── Error Handling
│   └── Automatic retry logic
└── Telemetry
    └── Built-in logging

Specialized Agents
├── Orchestrator: Coordinates workflow
├── ML Pipeline: Runs analysis
├── Security: Validates results
└── Reporting: Generates insights
```

**Talking Points:**
- "Microsoft Agent Framework gives us production patterns out of the box"
- "Each agent is independent but can collaborate"
- "Built-in memory management - agents remember context"

**Slide 11:** Context Engineering

**Content:**
```
CONTEXT ENGINEERING LAYERS

Session Memory (Short-term)
- Current conversation state
- Tool call history
- User preferences

Embeddings (Medium-term)
- Similar past queries
- Relevant documentation
- Code patterns

Knowledge Base (Long-term)
- Company policies
- API documentation
- Best practices

Result: Agents get smarter over time
```

**Slide 12:** The Mnemonic - "THE FOX CAN DANCE CALMLY"

**Content:**
```
T = Tools         (Agents use specialized tools)
H = Hooks         (Event-driven integration points)
E = Embeddings    (Vector search for context)

F = Frameworks    (Microsoft Agent Framework)
O = Orchestration (Coordinator agent pattern)
X = eXecution     (Async task handling)

C = Context       (Session + memory management)
A = Agents        (Specialized, single-responsibility)
N = Natural       (Conversational interfaces)

D = Data          (Structured I/O with Pydantic)
A = Autonomous    (Self-directed task completion)
N = Notifications (Event-driven alerts)
C = Compliance    (Built-in security/audit)
E = Extensions    (Plugin architecture)

C = Coordination  (Multi-agent workflows)
A = Analytics     (Telemetry and observability)
L = Logging       (Comprehensive audit trails)
M = Monitoring    (Health checks and metrics)
L = Load balancing (Horizontal scaling)
Y = Yieldability  (Graceful degradation)
```

**Slide 13:** Real-World Agent Patterns

**Examples:**
```
Customer Support Bot
├── Triage Agent (classifies inquiry)
├── Knowledge Agent (searches docs)
├── Escalation Agent (routes to human)
└── Satisfaction Agent (follows up)

Code Review System
├── Syntax Agent (checks style)
├── Security Agent (scans vulnerabilities)
├── Performance Agent (identifies bottlenecks)
└── Documentation Agent (suggests comments)

Data Pipeline
├── Ingestion Agent (fetches data)
├── Validation Agent (checks quality)
├── Transform Agent (cleans/enriches)
└── Storage Agent (persists results)
```

**Slide 14:** Agentic Design Best Practices

**Best Practices:**
1. **Single Responsibility:** Each agent does ONE thing well
2. **Clear Interfaces:** Pydantic models for all inputs/outputs
3. **Idempotent Operations:** Safe to retry
4. **Observable:** Log everything for debugging
5. **Fault Tolerant:** Graceful degradation
6. **Composable:** Agents can be mixed and matched

#### 🔍 CHECKPOINT 3 [~00:47 mark]

**Announcement:**
> "Copilot should be finishing up. Let's see if we have a complete application."

**Actions:**
1. Switch to VS Code
2. Show completed project
3. Scroll through file tree
4. Open README.md

**Show (1 minute):**

**File Tree:**
```
✓ All agent files complete
✓ UI components finished
✓ Tests generated
✓ Documentation written
```

**README.md:**
```markdown
# Spatial Anomaly Detection Pipeline

A production-quality multi-agent system for detecting...

## Quick Start
...

## Architecture
...
```

**Key Point:**
> "47 minutes ago, we interviewed John. Now we have a complete multi-agent system with UI, tests, and documentation. Every file follows best practices. Every function has docstrings. CI/CD pipelines are configured. This is production-ready code."

**Open CHANGELOG.md (30 seconds):**
```markdown
# Changelog

## [1.0.0] - 2025-01-15

### Added
- Multi-agent spatial anomaly detection system
- Four specialized agents...
- Microsoft Agent Framework integration...
```

**Key Point:**
> "Even the changelog is auto-generated. This is GitHub Spec Kit in action."

**Return to slides**

---

### [00:50-00:55] Code Walkthrough (5 min)

**Format:** Live code review  
**Energy Level:** 🔥 MEDIUM  
**Goal:** Show the quality of generated code

**Slide 15:** Let's Tour the Code

**Screen Share:** VS Code, methodically open files

#### Part 1: Project Structure (1 min)

**Show:**
```
.github/workflows/ci.yml   ← CI/CD ready
docs/adr/                  ← Architecture decisions
src/agents/                ← Microsoft Agent Framework
src/models/                ← Pydantic validation
tests/                     ← pytest suite
```

**Key Point:**
> "GitHub Spec Kit gives us this structure automatically. No manual setup needed."

#### Part 2: Orchestrator Agent (1.5 min)

**Open:** `src/agents/orchestrator_agent.py`

**Show:**
```python
class OrchestratorAgent(BaseAgent):
    def __init__(self, agent_id: str = "orchestrator"):
        super().__init__(agent_id)
        
        # Initialize child agents
        self.ml_agent = MLPipelineAgent()
        self.security_agent = SecurityAgent()
        self.reporting_agent = ReportingAgent()
    
    def execute(self, data_path: str):
        # Load data
        data = self.load_spatial_data(data_path)
        
        # Execute pipeline
        ml_results = self.ml_agent.execute(data)
        security_results = self.security_agent.execute(ml_results)
        report = self.reporting_agent.execute(ml_results, security_results)
        
        return OrchestratorResponse(
            ml_results=ml_results,
            security_results=security_results,
            report=report
        )
```

**Key Points:**
- "Clean separation of concerns"
- "Each agent is independent"
- "Orchestrator coordinates the flow"

#### Part 3: Data Models (1 min)

**Open:** `src/models/spatial_data.py`

**Show:**
```python
class SpatialDataPoint(BaseModel):
    id: int = Field(..., ge=0)
    latitude: float = Field(..., ge=-90, le=90)
    longitude: float = Field(..., ge=-180, le=180)
    timestamp: datetime
    zone_type: ZoneType
    value: float
    
    @validator('value')
    def value_must_be_positive(cls, v):
        if v < 0:
            raise ValueError('Value must be non-negative')
        return v
```

**Key Points:**
- "Pydantic provides type safety"
- "Validators catch errors early"
- "Self-documenting code"

#### Part 4: UI Components (1 min)

**Open:** `src/ui/app.py`

**Show:**
```python
def render_dashboard():
    st.markdown("## Control Panel")
    
    if st.button("🚀 Run Analysis"):
        orchestrator = st.session_state.orchestrator
        results = orchestrator.execute()
        st.session_state.results = results
        st.success("Analysis complete!")
```

**Key Points:**
- "Streamlit makes UI simple"
- "Session state management built in"
- "Four tabs as specified"

#### Part 5: Documentation (0.5 min)

**Open:** `docs/api.md`

**Show:**
- Auto-generated API documentation
- Method signatures with type hints
- Usage examples

**Key Point:**
> "All of this documentation was generated automatically from the code. As the code changes, docs stay in sync."

**Transition:**
> "Now let's see this system actually run."

---

### [00:55-01:15] LIVE DEMO (20 min)

**Format:** Working application demonstration  
**Energy Level:** 🔥🔥🔥 HIGH  
**Goal:** Wow the audience

---

#### Part 1: Install & Launch [00:55-00:58 = 3 min]

**Terminal commands (live):**

```bash
# Navigate to project
cd spatial-anomaly-detection

# Install dependencies
pip install -r requirements.txt

# Generate mock data
python -m src.utils.data_generator

# Launch app
streamlit run src/ui/app.py
```

**While installing (talk through it):**
> "We're installing the dependencies now. Looking at requirements.txt, we've got:
> - Streamlit for the UI
> - scikit-learn for ML
> - Pydantic for data validation
> - Microsoft Agent Framework
>
> The data generator is creating 1000 GIS coordinate points with about 10% anomalies injected - spatial outliers and restricted zone violations.
>
> And now Streamlit is launching..."

**Browser opens:** `http://localhost:8501`

---

#### Part 2: Dashboard Demo [00:58-01:15 = 17 min]

**Tab 1: Dashboard [00:58-01:01 = 3 min]**

**Show:**
- Clean dashboard with "Run Analysis" button
- Sidebar with agent status

**Action:** Click "Run Analysis"

**Narrate the progress:**
> "Watch the progress bar:
> - 10% → Orchestrator initializing
> - 25% → Loading spatial data (1000 points)
> - 45% → ML Pipeline Agent detecting anomalies
> - 70% → Security Agent validating risks
> - 90% → Reporting Agent generating summary
> - 100% → Complete!"

**Show:**
- Success message
- Balloons animation 🎈

**Key Point:**
> "This workflow - orchestrator coordinating three specialized agents - is exactly what we designed in the interview with John 50 minutes ago."

---

**Tab 2: Results & Analysis [01:01-01:06 = 5 min]**

**Show Executive Summary:**
```
Total Anomalies: 87
System Health: 🟡 WARNING
High Risk: 12
Medium Risk: 31
```

**Show Risk Distribution Chart:**
- Bar chart showing Critical/High/Medium/Low breakdown

**Key Point:**
> "The Reporting Agent generated this executive summary automatically. Notice how it classifies risk levels - this came from our Security Agent's validation."

**Show Map Visualization:**
- Interactive map with red markers for anomalies
- Zoom into a cluster
- Click on a high-risk marker

**Key Point:**
> "These red markers are anomalies detected by our ML Pipeline Agent using Isolation Forest. The size represents confidence score. This particular one is in a restricted zone, which is why it's flagged as high risk."

**Show Top Concerns:**
```
1. HIGH: Unauthorized activity in restricted zone at (37.8234, -122.4456)
2. HIGH: Anomalous value 94.2 exceeds threshold
3. MEDIUM: Elevated value 76.8 in commercial zone
```

**Show Recommendations:**
```
🚨 Immediate Action: Investigate all critical alerts in restricted zones
⚠️ Enhanced Monitoring: Deploy additional sensors in high-risk areas
📊 Focus Area: restricted zones show highest concentration (12 incidents)
```

**Key Point:**
> "These recommendations are generated by the Reporting Agent based on the analysis. It's actionable intelligence, not just raw data."

---

**Tab 3: Agent Monitor [01:06-01:10 = 4 min]**

**Show Execution Flow:**
```
1️⃣ Orchestrator → ✅ Initialized
   └─ 1000 points loaded

2️⃣ ML Pipeline → ✅ Completed
   └─ 87 anomalies (245.7ms)

3️⃣ Security → ✅ Validated
   └─ 12 high risk (15.3ms)

4️⃣ Reporting → ✅ Generated
   └─ Status: warning (8.2ms)
```

**Key Point:**
> "This is the Agent HQ integration we discussed. You can see exactly what each agent did and how long it took. This is crucial for debugging and optimization."

**Show Agent Activity Logs:**

```
10:23:45.123 | orchestrator | Loading spatial data | {"path": "data/mock/spatial_data.json"}
10:23:45.456 | orchestrator | Data loaded | {"points": 1000}
10:23:45.457 | orchestrator | Executing ML Pipeline Agent | {"points": 1000}
10:23:45.703 | ml_pipeline_agent | Detecting anomalies | Started
10:23:45.948 | ml_pipeline_agent | Anomalies detected | {"count": 87, "time_ms": 245.7}
...
```

**Key Point:**
> "Every action is logged. If something goes wrong in production, you have a complete audit trail."

**Show Performance Metrics:**
- Bar chart showing execution time per agent
- ML Pipeline: 245ms
- Security: 15ms
- Reporting: 8ms

**Key Point:**
> "The entire pipeline completed in under 300 milliseconds. This is production-ready performance."

**Connect Back to Teaching:**
> "Remember when we talked about Context Engineering and agent memory? The orchestrator is tracking all of this state in its session memory. That's how it generates this execution trace."

---

**Tab 4: SRE Dashboard [01:10-01:13 = 3 min]**

**Show System Health:**
```
Status: 🟡 Warning
Uptime: 100%
Success Rate: 100%
Avg Response Time: 269ms
```

**Show Metrics:**
- Total Requests: 1
- Data Points Processed: 1000
- Anomalies Detected: 87 (8.7%)
- High Priority Alerts: 12

**Show Latency Breakdown:**
- Component latency graph
- ML Pipeline: 246ms (91%)
- Security: 15ms (6%)
- Reporting: 8ms (3%)

**Key Point:**
> "This is the GitHub Azure SRE integration. In production, this would connect to Azure Monitor for alerting and dashboards. You'd see these metrics in your existing operations tools."

**Show Error Tracking:**
```
✅ No errors detected in last execution
Recent Errors: None in last 24 hours
```

**Key Point:**
> "Clean run. But if there were errors, they'd appear here with full stack traces."

---

#### Part 5: Quick Code Dive [01:13-01:15 = 2 min]**

**Switch to VS Code:**

**Open:** `src/agents/orchestrator_agent.py`

**Scroll to execute method:**
```python
def execute(self, data_path: str) -> OrchestratorResponse:
    # Step 1: Load data
    data_points = self.load_spatial_data(data_path)
    self._add_to_trace("Data loaded", {"points": len(data_points)})
    
    # Step 2: ML Pipeline
    self._add_to_trace("Executing ML Pipeline Agent")
    ml_results = self.ml_agent.execute(data_points)
    
    # Step 3: Security
    self._add_to_trace("Executing Security Agent")
    security_results = self.security_agent.execute(ml_results.anomalies)
    
    # Step 4: Reporting
    self._add_to_trace("Executing Reporting Agent")
    report = self.reporting_agent.execute(ml_results, security_results)
    
    return OrchestratorResponse(...)
```

**Key Point:**
> "This is what you just watched execute. Clean, readable, production-quality code. The `_add_to_trace` calls are what generated the execution logs you saw in the Agent Monitor."

**Transition:**
> "Now let's connect this back to your specific challenges at ESRI."

---

### [01:15-01:25] Map to ESRI Challenges (10 min)

**Format:** Bridge to customer context  
**Energy Level:** 🔥🔥 MEDIUM-HIGH

**Slide 16:** From Demo to Reality: ESRI Architecture

**Content:**
```
DEMO SYSTEM              →    ESRI PRODUCTION

Mock GIS Data            →    Real spatial data streams
Isolation Forest         →    Advanced ML pipelines
4 Basic Agents          →    20+ specialized agents
Streamlit Dashboard      →    Enterprise UI integration
Local Processing         →    Azure cloud deployment
```

**Slide 17:** Solving ESRI's Specific Challenges

**Challenge 1: Security Concerns (AWS key compromise)**

**Demo Solution:**
```python
# Show in code:
from azure.identity import ManagedIdentity

class SecurityAgent(BaseAgent):
    def __init__(self):
        # No hardcoded credentials!
        self.credential = ManagedIdentity()
```

**Talking Point:**
> "In the demo, we simulated security validation. In your production system, we'd use Azure Managed Identities - no keys in code, no keys in config. Token-based authentication managed by Azure."

**Challenge 2: Architectural Complexity ('bolted-together')**

**Demo Solution:**
- Show agent separation diagram
- Each agent is independent
- Clear interfaces (Pydantic models)
- Easy to test in isolation

**Talking Point:**
> "Instead of a monolithic system where everything is intertwined, each agent has a single responsibility. Want to upgrade the ML algorithm? Only touch the ML Pipeline Agent. Want to change alert logic? Only touch the Security Agent. No cascading changes."

**Challenge 3: ML Pipeline for UE Log Analysis**

**Demo Solution:**
```python
# Show ML Pipeline Agent
class MLPipelineAgent(BaseAgent):
    def detect_anomalies(self, data_points):
        # Isolation Forest for spatial data
        ...
```

**Talking Point:**
> "We used Isolation Forest for spatial anomalies. The exact same agent pattern works for your UE log analysis:
> - Create a LogAnalysisAgent
> - Feed it UE logs instead of GIS coordinates
> - Use the same Security Agent for validation
> - Same Reporting Agent for summaries
>
> The architecture is reusable."

**Challenge 4: Operational Overhead (Multi-cloud)**

**Demo Solution:**
- Show Azure-native stack
- Single cloud provider
- Integrated monitoring

**Talking Point:**
> "By consolidating to Azure:
> - One bill, not two
> - No data egress charges between AWS and Azure
> - Unified monitoring with Azure Monitor
> - Simplified security (one set of IAM policies)
> - Better volume discounts"

**Slide 18:** Migration Path Visualization

```
CURRENT STATE                    TRANSITION              FUTURE STATE

AWS (Frontend)                   Phase 1:                Azure (Everything)
- EC2 instances         →       Lift & shift     →      - App Services
- ALB                           to Azure                 - Front Door
- CloudFront                                            - CDN
                                Phase 2:                 - Container Apps
Azure (Backend)         →       Containerize     →
- Services              →       workloads        →      Benefits:
- Databases                                             - 40% cost reduction
                                Phase 3:                - Unified operations
                        →       Add agents       →      - Enhanced security
                                                        - ML pipelines built-in
```

**Slide 19:** Discussion - Your Use Cases

**Open the floor (5 min):**

**Prompt questions:**
1. "What other ESRI workflows could benefit from this agent approach?"
2. "What data sources would you want to connect first?"
3. "Who are the stakeholders who need visibility into these systems?"

**Listen for:**
- Specific pain points
- Budget concerns
- Timeline constraints
- Technical constraints

**Capture on whiteboard/screen:**
- Note their use cases
- Prioritize top 3
- Identify quick wins

---

### [01:25-01:30] Wrap-Up & Next Steps (5 min)

**Format:** Summary and action items  
**Energy Level:** 🔥🔥🔥 HIGH (Strong finish)

**Slide 20:** What We Accomplished Today

**Content:**
```
IN 90 MINUTES:

✓ Interviewed John to extract requirements (10 min)
✓ Generated Product Requirement Prompt (5 min)  
✓ Copilot built complete multi-agent system (15 min build time)
✓ Deployed and demonstrated working application
✓ Connected to your specific ESRI challenges

TOTAL HUMAN EFFORT: ~30 minutes
TOTAL BUILD TIME: ~15 minutes
RESULT: Production-ready code
```

**Slide 21:** Key Takeaways

**The Three Pillars:**

1. **Vibe Coding**
   - Stay in flow, let AI handle boilerplate
   - Focus on logic and creativity

2. **Spec-Driven Development**
   - Write PRPs before code
   - Ensure alignment between intent and implementation

3. **MetaPrompt Interviewing**
   - Extract requirements conversationally
   - Turn stakeholder answers into specifications

**The Power:**
> "This isn't magic. It's methodology. And it's learnable."

**Slide 22:** Next Steps for ESRI

**Immediate (This Week):**
1. ✅ I'll share the complete PRP with you
2. ✅ You receive the MetaPrompt question framework
3. ✅ You get access to this presentation and code

**Short-term (Next 2 Weeks):**
1. 📅 Schedule Architecture Design Session (ADS)
   - Deep dive into your spatial data pipeline
   - Identify agent architecture for your use case
   - Define Azure migration approach

2. 🔬 Build Proof-of-Concept
   - Apply this process to one ESRI workflow
   - Use real data subset
   - Demonstrate to stakeholders

**Medium-term (30-90 Days):**
1. 🏗️ Production Pilot
   - Deploy first agent system to Azure
   - Monitor performance
   - Gather feedback

2. 📊 Measure ROI
   - Development time savings
   - Operational cost reduction
   - Security improvements

**Slide 23:** Resources You're Receiving

**What I'm sharing:**
```
📦 GitHub Repository
├── Complete PRP (spatial-anomaly-detection-prp.md)
├── PRP Template (reusable for any project)
├── MetaPrompt Interview Guide
├── This presentation (slide deck + notes)
├── Demo application source code
└── Setup instructions

🔗 Repository: github.com/msftsean/efficient-ai-engineering-demo
```

**Slide 24:** Final Offer

**Script:**
> "I want to leave you with this:
>
> **Everything you saw today is replicable.** You don't need special tools. You don't need a massive budget. You need:
> 1. GitHub Copilot (which you probably already have)
> 2. A good PRP
> 3. The willingness to try
>
> The PRP we used today took me 30 minutes to write based on the interview. The build took 15 minutes. The demo speaks for itself.
>
> **You can do this for your team.**"

**Slide 25:** Thank You + Q&A

**Content:**
```
Questions?

Topics we can dive deeper on:
- Microsoft Agent Framework specifics
- Azure architecture for your use case
- PRP best practices
- MetaPrompt interviewing techniques
- GitHub Spec Kit implementation
- Migration strategy from AWS
```

**Open Floor:**
- Take remaining questions (5-10 min if time allows)
- Capture action items
- Schedule follow-up ADS

---

## 📊 Timing Summary

| Section | Duration | Cumulative | Energy |
|---------|----------|------------|--------|
| Opening | 5 min | 0:05 | 🔥🔥🔥 |
| Interview | 10 min | 0:15 | 🔥🔥 |
| Generate PRP | 5 min | 0:20 | 🔥🔥🔥 |
| Teach + Checkpoints | 30 min | 0:50 | 🔥🔥 |
| Code Walkthrough | 5 min | 0:55 | 🔥 |
| Live Demo | 20 min | 1:15 | 🔥🔥🔥 |
| ESRI Mapping | 10 min | 1:25 | 🔥🔥 |
| Wrap-Up | 5 min | 1:30 | 🔥🔥🔥 |

---

## 🎯 Success Checklist

**Pre-Session:**
- [ ] Test GitHub Copilot access
- [ ] Verify screen sharing works
- [ ] Have PRP ready to customize
- [ ] Identify volunteer (John)
- [ ] Test demo app once, then delete

**During Session:**
- [ ] No dead air time
- [ ] Hit all 3 checkpoints
- [ ] Demo completes successfully
- [ ] Tie back to ESRI challenges
- [ ] Capture action items

**Post-Session:**
- [ ] Share repository link
- [ ] Schedule ADS
- [ ] Send follow-up email
- [ ] Gather feedback

---

## 🚨 Emergency Protocols

See `troubleshooting.md` for detailed emergency responses.

**Quick reference:**
- **Build fails:** Show backup, debug briefly (2 min max), move on
- **Build too slow:** Extend teaching, skip SRE tab
- **Demo crashes:** Have screenshots ready, discuss code instead
- **Volunteer freezes:** Have backup questions ready
- **Technical issues:** Always have backup slides

---

**This run of show ensures no dead time, maintains high energy, and delivers maximum value to ESRI stakeholders. Good luck! 🚀**
