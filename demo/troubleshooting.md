# Troubleshooting Guide: Emergency Response Protocols

**When things go wrong during your presentation, stay calm and use these protocols.**

---

## 🎯 Golden Rule

> **Never panic. Every issue has a solution. Your confidence matters more than perfection.**

---

## 📋 Quick Reference

| Issue | Response Time | Solution Section |
|-------|---------------|------------------|
| Copilot won't start | < 30 sec | [#1 Copilot Issues](#1-copilot-issues) |
| Build fails/errors | < 2 min | [#2 Build Problems](#2-build-problems) |
| Build too slow | < 1 min | [#3 Timing Issues](#3-timing-issues) |
| Demo app crashes | < 30 sec | [#4 Demo Problems](#4-demo-problems) |
| Screen share fails | < 30 sec | [#5 Technical Glitches](#5-technical-glitches) |
| Volunteer no-show | Immediate | [#6 People Problems](#6-people-problems) |
| Running behind | Continuous | [#7 Time Management](#7-time-management) |
| Audience disengaged | Continuous | [#8 Engagement Issues](#8-engagement-issues) |

---

## 1. Copilot Issues

### 🔴 Problem: Copilot Won't Start / Not Responding

**Symptoms:**
- Copilot Chat doesn't open
- No code suggestions appearing
- "Copilot unavailable" message

**Immediate Response (< 30 sec):**

**Script:**
> "Let me check my Copilot connection... [try to restart]"

**Actions:**
1. Check VS Code status bar for Copilot icon
2. Click Copilot icon → Check status
3. If offline: "Sign in to GitHub Copilot"

**If Quick Fix Doesn't Work (30 sec - 2 min):**

**Script:**
> "You know what? Rather than troubleshoot in real-time, let me show you a system I built using this exact process. This actually gives us more time to examine the code quality."

**Pivot to backup presentation immediately.**

---

### 🟡 Problem: Copilot Gives Poor/Wrong Suggestions

**Symptoms:**
- Code doesn't match PRP
- Syntax errors in generated code
- Missing key features

**Immediate Response:**

**Script:**
> "Interesting - Copilot is being creative here. Let me refine the prompt..."

**Actions:**
1. Edit the PRP to be more specific
2. Add clarifying instructions
3. Try again

**If Still Not Working (2 attempts max):**

**Script:**
> "This is actually a great teaching moment about prompt engineering. Sometimes you need to iterate. But for time, let me show you a successful build using this exact PRP."

**Pivot to backup.**

---

### 🟡 Problem: Copilot Rate Limited

**Symptoms:**
- "Rate limit exceeded" error
- Copilot stops mid-generation

**Immediate Response:**

**Script:**
> "Copilot is taking a quick break - we've been using it heavily today. Perfect timing to switch to the completed example I prepared."

**Pivot to backup.**

**Note:** This is rare but possible with heavy usage.

---

## 2. Build Problems

### 🔴 Problem: Build Fails Completely

**Symptoms:**
- Copilot returns errors
- Files not being created
- Generation stops

**Immediate Response (Try once, < 2 min):**

**Script:**
> "Let me check the error... [read error] ... Ah, I see. Let me adjust the prompt..."

**Actions:**
1. Read the error message
2. If simple (missing semicolon, syntax): Fix and restart
3. If complex: Pivot

**If Not Resolved in 2 Minutes:**

**Script:**
> "You know what? Debugging live isn't the best use of our time. Let me show you something better - a complete build using this PRP. We'll have more time to explore the architecture this way."

**Pivot to backup presentation.**

---

### 🟡 Problem: Build Generates Incomplete Code

**Symptoms:**
- Files created but empty
- Functions without implementations
- Missing key components

**Immediate Response:**

**Script:**
> "Copilot started the structure - great! Let me show you what the complete version looks like."

**Actions:**
1. Acknowledge what WAS generated
2. Highlight the progress
3. Switch to complete version
4. Show comparison

**Script for Comparison:**
> "See how Copilot started with [X]? The completed version extends this to include [Y and Z]. Same architecture, just fully implemented."

---

### 🟡 Problem: Build Has Errors But Mostly Works

**Symptoms:**
- Most files generated correctly
- A few errors in console
- 80% complete

**Immediate Response:**

**Script:**
> "Copilot did great work here - just a few minor errors. In a real scenario, we'd fix these, but for our demo, let me show you the polished version."

**Actions:**
1. Show what worked well
2. Minimize what didn't
3. Switch to complete version
4. Keep positive energy

---

## 3. Timing Issues

### 🟡 Problem: Build Taking Too Long (>20 min)

**Symptoms:**
- Progress bar stuck
- Files generating very slowly
- Approaching 20-minute mark

**Warning Threshold:** 15 minutes

**At 15-Minute Mark:**

**Script:**
> "Copilot is being thorough today. Rather than wait, let me switch to a completed build using this exact PRP. This way we'll have more time for the demo."

**Actions:**
1. Don't wait until 20 minutes
2. Pivot at 15 minutes
3. Show progress made so far
4. Switch to complete version

---

### 🔴 Problem: Running Behind Schedule

**Symptoms:**
- 10+ minutes behind timeline
- Critical sections not covered
- Demo time shrinking

**Immediate Adjustments:**

**What to Compress (in order):**

1. **Vibe Coding segment:** 7 min → 4 min
   - Hit only key points
   - Skip examples
   - Move faster

2. **Spec-Driven segment:** 10 min → 6 min
   - Show PRP quickly
   - Skip detailed explanation
   - Focus on structure only

3. **Key Capabilities:** 13 min → 8 min
   - Skip mnemonic explanation
   - Hit only frameworks and agents
   - Move quickly

4. **Code Walkthrough:** 5 min → 2 min
   - Show structure only
   - Skip deep dives
   - Quick tour

**What NEVER to Skip:**
- Opening (sets tone)
- Interview (it's unique)
- Demo (it's the payoff)
- ESRI mapping (it's their value)
- Wrap-up (call to action)

**Emergency Compression:**

If 20+ minutes behind:
- Skip teaching segments
- Go straight to demo
- Explain concepts during demo
- Extend ESRI mapping time

---

### 🟡 Problem: Running Ahead of Schedule

**Symptoms:**
- Finished demo at 1:05 (should be 1:15)
- 10+ minutes of unexpected time

**What to Add:**

1. **Extended Code Walkthrough (5 min)**
   - Deeper dive into agent implementation
   - Show more files
   - Explain design decisions

2. **Live Coding Demo (5 min)**
   - Add a small feature live
   - Show how to extend an agent
   - Demonstrate TDD

3. **Extended Q&A (10 min)**
   - Open floor early
   - Deep dive on interests
   - Discuss implementation details

4. **Bonus Content (varies)**
   - Show ADRs in detail
   - Walk through CI/CD pipeline
   - Demonstrate debugging

---

## 4. Demo Problems

### 🔴 Problem: Demo App Won't Launch

**Symptoms:**
- `streamlit run` fails
- Error messages in terminal
- Port already in use

**Immediate Response (< 1 min):**

**Script:**
> "Let me check the terminal... [read error]"

**Quick Fixes:**

**Error: Port in use**
```bash
# Kill existing process
lsof -ti:8501 | xargs kill -9
# Restart
streamlit run src/ui/app.py
```

**Error: Module not found**
```bash
# Reinstall
pip install -r requirements.txt --force-reinstall
```

**Error: File not found**
```bash
# Generate data
python -m src.utils.data_generator
```

**If Not Fixed in 1 Minute:**

**Script:**
> "Rather than troubleshoot, let me show you screenshots of the running app, and we'll walk through the code instead."

**Actions:**
1. Show screenshots of working app
2. Walk through code
3. Explain what each part does
4. Show architecture diagrams

---

### 🟡 Problem: Demo App Crashes During Presentation

**Symptoms:**
- App was working, now crashed
- Error in browser
- Streamlit connection lost

**Immediate Response:**

**Script:**
> "Let me reload that... [refresh browser]"

**Quick Fix:**
- Refresh browser first
- If that doesn't work, check terminal
- If error persists, restart Streamlit

**If Crashes Again:**

**Script:**
> "You know what? Let me show you the code that powers this, and then we'll look at screenshots of it running."

**Actions:**
1. Switch to code
2. Explain implementation
3. Show screenshots
4. Keep momentum

---

### 🟡 Problem: Demo Features Don't Work as Expected

**Symptoms:**
- Button doesn't respond
- Map doesn't load
- Data doesn't display

**Immediate Response:**

**Script:**
> "Interesting - this occasionally happens with [component]. Let me show you what this should look like..."

**Actions:**
1. Switch to screenshots
2. Explain expected behavior
3. Show code that implements it
4. Move to next section

**Never:**
- ❌ Spend more than 2 minutes debugging
- ❌ Apologize excessively
- ❌ Let energy drop

---

## 5. Technical Glitches

### 🔴 Problem: Screen Share Fails

**Symptoms:**
- Can't share screen
- Audience can't see your screen
- Screen share frozen

**Immediate Response:**

**Script:**
> "Let me reconnect my screen share... one moment..."

**Actions:**
1. Stop screen share
2. Start screen share again
3. Verify audience can see

**If Doesn't Work:**

**Script:**
> "Technical difficulty with screen share. Let me try a different approach..."

**Options:**
1. Share specific window instead of screen
2. Stop video, try again
3. Reconnect to meeting
4. Use backup device if available

**Worst Case:**

**Script:**
> "While we troubleshoot screen share, let me verbally walk you through what you'd be seeing..."

**Continue presenting verbally while fixing.**

---

### 🟡 Problem: Audio Issues

**Symptoms:**
- Audience can't hear you
- Audio cutting in and out
- Echo or feedback

**Immediate Response:**

**Script in Chat:**
> "Can you hear me? Type in chat if audio is working."

**Quick Fixes:**
- Mute/unmute
- Switch to phone audio
- Use different headset
- Check system audio settings

**If Persistent:**
- Use chat to communicate
- Type key points
- Have participant read them
- Fix audio offline

---

### 🟡 Problem: Internet Connection Drops

**Symptoms:**
- Meeting freezes
- Can't access Copilot
- Can't share screen

**Immediate Actions:**
1. Switch to phone hotspot
2. Reconnect to meeting
3. Notify participants via chat/email

**Backup Plan:**
- Reschedule if connection unstable
- Share recording later
- Send materials via email

---

## 6. People Problems

### 🟡 Problem: Volunteer (John) Is a No-Show

**Symptoms:**
- John not in meeting
- Can't reach John
- Time for interview section

**Immediate Response:**

**Script:**
> "Looks like John is running behind. That's okay - I'll play both roles and show you how the interview process works."

**Actions:**
1. Do the interview solo
2. Ask questions out loud
3. Answer them yourself
4. Show the captured requirements

**Benefits:**
- Saves time (5 minutes)
- More control
- Can be faster
- Still demonstrates methodology

---

### 🟡 Problem: Volunteer Gives Vague Answers

**Symptoms:**
- "I don't know"
- "Whatever you think"
- Not engaging

**Immediate Response:**

**Use Prompting Techniques:**

❌ **Don't:** "What do you need?"  
✅ **Do:** "Would you prefer A or B?"

❌ **Don't:** "Tell me about your requirements"  
✅ **Do:** "I'm guessing you need X, Y, or Z - which resonates?"

**Offer Examples:**
> "For instance, other teams need real-time alerts. Does that match your needs?"

**Guide Gently:**
> "Let me suggest something based on what you've said: [suggestion]. Does that sound right?"

---

### 🟡 Problem: Participant Asks Disruptive Questions

**Symptoms:**
- Off-topic questions
- Detailed technical questions
- Derailing the flow

**Response Strategy:**

**Acknowledge:**
> "Great question! Let me..."

**Options:**

**If relevant:**
> "...address that in the next section. Hold that thought."

**If off-topic:**
> "...follow up with you after the presentation. I want to make sure we cover the core material for everyone."

**If time-consuming:**
> "...that's a deep topic. Can we schedule a separate call to dive into that?"

**Never:**
- ❌ Ignore the question
- ❌ Be dismissive
- ❌ Let one person dominate

---

## 7. Time Management

### Continuous Monitoring

**Check Time After Each Section:**

| Section | Should Complete By | If Behind | If Ahead |
|---------|-------------------|-----------|----------|
| Opening | 00:05 | Skip stories | Add context |
| Interview | 00:15 | 3 questions | 7 questions |
| PRP Gen | 00:20 | Quick show | Detailed show |
| Teach 1 | 00:27 | 4 min | 9 min |
| Teach 2 | 00:37 | 6 min | 12 min |
| Teach 3 | 00:50 | 8 min | 15 min |
| Code Tour | 00:55 | 2 min | 8 min |
| Demo | 01:15 | Skip SRE tab | Show all features |
| ESRI Map | 01:25 | 7 min | 12 min |
| Wrap | 01:30 | Quick close | Extended Q&A |

---

### Critical Time Checkpoints

**⏰ 20:00 Mark:**
- Should be starting teaching
- If not, compress PRP generation

**⏰ 50:00 Mark:**
- Should be ready for code walkthrough
- If not, skip final teaching segment

**⏰ 55:00 Mark:**
- MUST start demo
- This is non-negotiable
- Demo is the payoff

**⏰ 75:00 Mark:**
- Should start ESRI mapping
- This connects everything
- Don't skip this

---

## 8. Engagement Issues

### 🟡 Problem: Audience Seems Bored

**Symptoms:**
- No questions
- Low chat activity
- Visible disengagement

**Immediate Fixes:**

**1. Ask Direct Questions:**
> "Show of hands - who has used Copilot before?"

**2. Use Chat:**
> "Type in chat: What's your biggest development pain point?"

**3. Show Something Cool:**
- Jump ahead to exciting part
- Show surprising code
- Demonstrate quick win

**4. Change Energy:**
- Stand up (if sitting)
- Vary your voice
- Show enthusiasm
- Tell a story

**5. Make It About Them:**
> "Imagine if your team could build [X] in 15 minutes. What would you build first?"

---

### 🟡 Problem: Too Many Questions

**Symptoms:**
- Questions interrupting flow
- Losing time
- Behind schedule

**Response:**

**For Good Questions:**
> "Excellent question - let me address that in [next section]. Keep them coming!"

**For Time-Consuming Questions:**
> "That's a deep topic that deserves its own discussion. Can we schedule a follow-up call?"

**Set Boundaries:**
> "I want to make sure we get through all the material. Let's hold questions until the end of each section."

**Batch Questions:**
> "Great questions building up! Let me address all of them after the demo."

---

## 9. Content Issues

### 🟡 Problem: Realized You Made a Mistake

**Symptoms:**
- Said something wrong
- Showed incorrect info
- Misrepresented a feature

**Response:**

**If Minor:**
- Correct quickly and move on
- Don't dwell on it

**If Major:**
**Script:**
> "Actually, let me correct that - [correct information]. Thanks for keeping me honest!"

**If You're Unsure:**
> "You know, I want to double-check that. Let me verify and follow up with the accurate information."

**Never:**
- ❌ Make up information
- ❌ Pretend you were right
- ❌ Get defensive

---

### 🟡 Problem: Forgot Important Point

**Symptoms:**
- Moved past section
- Realized you skipped something
- Audience needs the info

**Response:**

**If Next Section:**
> "Before we move on, let me add one important point about [previous topic]..."

**If Much Later:**
> "This reminds me - I wanted to circle back to [topic] from earlier..."

**If Never:**
- If not critical, let it go
- Mention in follow-up email
- Add to Q&A if it comes up

---

## 10. Confidence Maintenance

### 😰 Problem: Feeling Nervous/Losing Confidence

**Symptoms:**
- Speaking too fast
- Making mistakes
- Mind going blank

**Immediate Actions:**

**1. Pause and Breathe:**
- Take a 2-second pause
- One deep breath
- Nobody will notice

**2. Drink Water:**
- Gives you a moment
- Resets your pace
- Perfectly natural

**3. Acknowledge:**
> "Let me slow down for a second..."

**4. Remember:**
- You're the expert
- Audience wants you to succeed
- Small mistakes don't matter
- You're helping them

**5. Reset Energy:**
- Smile
- Sit up straight
- Remember why this matters

---

## 📞 Emergency Escalation

### When to Reschedule

Consider rescheduling if:
- ❗ Internet repeatedly drops
- ❗ Critical technical failure (can't demo at all)
- ❗ Severe audio/video issues
- ❗ Multiple major problems stacking

**Reschedule Script:**
> "Team, I want to deliver the best experience possible. We're experiencing [issues] that are impacting the quality. Rather than push through, let's reschedule so I can give you the complete, high-quality presentation you deserve. I apologize for the inconvenience. When works for everyone?"

### When to Power Through

You CAN complete the presentation if:
- ✅ Backup app works (even if live build fails)
- ✅ Screen share works
- ✅ Audio works
- ✅ You can show the value

---

## 🎯 Success Mantras

**When Things Go Wrong:**

> "Perfection is impossible. Excellence is always achievable."

> "The audience won't remember the glitches. They'll remember the value."

> "Every expert was once a beginner who didn't give up."

> "This isn't about me. It's about helping them."

> "I've prepared. I've got backups. I've got this."

---

## ✅ Recovery Checklist

After any issue:

- [ ] Acknowledge it (briefly)
- [ ] Fix it or pivot (quickly)
- [ ] Move forward (confidently)
- [ ] Never apologize repeatedly
- [ ] Maintain high energy
- [ ] Focus on value delivered

---

## 📊 Post-Issue Reflection

After the presentation, note:

1. What went wrong?
2. What was the cause?
3. How did you handle it?
4. What would you do differently?
5. What to improve for next time?

Update this guide based on your experience!

---

**Remember: Your confidence and recovery matter more than avoiding issues entirely. Handle problems with grace, and your audience will respect you even more.** 🚀
