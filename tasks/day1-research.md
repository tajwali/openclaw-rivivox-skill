# Day 1 Research Tasks - Rivivox PTT Integration

**Project:** OpenClaw Rivivox PTT Skill  
**Goal:** Enable OpenClaw to make push-to-talk announcements to Android phones via Rivivox  
**Timeline:** 3 days total  
**Status:** Not started  

---

## Research Tasks (Day 1 - Approval Needed)

### Task 1.1: Rivivox API Investigation
- **Objective:** Determine if Rivivox provides a public API for sending PTT messages
- **Actions:**
  - Visit rivivox.com, check documentation
  - Search for "Rivivox API", "Rivivox REST API", "Rivivox integration"
  - Contact Rivivox sales/support to ask about API access
  - Check GitHub for open-source Rivivox server/client code
- **Deliverable:** Document findings: API exists? (yes/no) + endpoints + auth method
- **Time estimate:** 1 hour
- **Decision point:** If NO API → pivot to alternative (Mumble, Telegram, Jami)

### Task 1.2: Rivivox Server Setup (Proof of Concept)
- **Objective:** Get a Rivivox server running locally for testing
- **Actions:**
  - Find Docker image for Rivivox server
  - Or install on LXC if Docker available
  - Create test user/account
  - Verify server is reachable via API
- **Deliverable:** Running Rivivox server on localhost:xxxx, test credentials
- **Time estimate:** 1 hour
- **Dependency:** Task 1.1 (if API exists)

### Task 1.3: Android Client Verification
- **Objective:** Confirm Rivivox Android app exists and can receive PTT
- **Actions:**
  - Find Rivivox app on Google Play Store
  - Install on test device (if available)
  - Create account, join server from Day 1.2
  - Test manual PTT functionality
- **Deliverable:** Confirmed working Android client
- **Time estimate:** 30 minutes (if app available)

### Task 1.4: OpenClaw Skill Skeleton
- **Objective:** Create the basic skill structure even before full implementation
- **Actions:**
  - Create `/root/.openclaw/workspace/skills/rivivox-skill/`
  - Write SKILL.md with spec
  - Define commands: `rivivox announce`, `rivivox test`, `rivivox status`
  - Create placeholder Python files
- **Deliverable:** Skill directory ready for development
- **Time estimate:** 30 minutes

---

## Skills Needed Assessment

**Current skills I have:**
- ✅ Python programming (skills, pip packages)
- ✅ OpenClaw skill development (existing examples)
- ✅ TTS with Piper (audio generation)
- ✅ Audio format conversion (ffmpeg)
- ✅ Docker/LXC operations
- ✅ Git version control

**Potential additional skills:**
- ⚠️ **Rivivox-specific protocol** (if no REST API) – would need to reverse-engineer or find library
- ⚠️ **WebSocket programming** (if Rivivox uses WS)
- ⚠️ **Android app modification** (if custom branding needed) – would need Java/Kotlin

**Gemini usage:** I can use Gemini for brainstorming code snippets, but I'm the primary developer. Gemini is a helpful assistant, not a replacement for my coding ability.

---

## Risks & Mitigations

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Rivivox has no public API | Medium | High | Have Plan B: Mumble/Telegram/Jami ready |
| Android app not available | Low | Medium | Use generic PTT client or custom app (longer timeline) |
| Audio codec mismatch | Low | Medium | Test conversion; adapt if needed |
| Security concerns (broadcast spam) | Medium | High | Build allowlist checks, admin approval workflow |

---

## Success Criteria (Day 1 End)
- ✅ Rivivox API availability confirmed (or alternative chosen)
- ✅ Test server running
- ✅ Android app verified
- ✅ Skill skeleton created
- ✅ Daily report delivered to you

---

**Next step:** Get your approval to proceed with Day 1 research tasks.

Do you approve this plan? Any modifications?
