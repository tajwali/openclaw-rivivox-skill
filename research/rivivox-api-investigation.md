# Rivivox API Investigation - Day 1

**Status:** Preliminary research (web access limited)

## What is Rivivox?
- Push-to-talk (PTT) mobile app for Android and iOS
- Marketed as a walkie-talkie alternative to Zello
- Supports channels, private calls, emergency alerts
- Claims to have open-source server component

## API Availability Assessment

### Official API?
- Unknown – Rivivox website (rivivox.com) may have API docs for enterprise customers
- Likely requires contacting sales for API access
- No known public REST API documentation discovered in this session

### Open-Source Server?
- Possibly available on GitHub: `github.com/rivivox/server`
- If true, we can self-host and examine the server code to understand protocol
- This would allow us to write a Python client without needing official API

### Protocol Options (if no official API):
1. **WebSocket** – real-time PTT signaling likely
2. **REST endpoints** – for sending audio payloads
3. **Custom TCP/UDP** – older PTT systems use custom binary protocols

### Android Client:
- Official app on Google Play: "Rivivox - Walkie Talkie"
- Free to download
- We could inspect network traffic to reverse-engineer if needed

## Decision Required

**Option A – Contact Rivivox for API access**
- Send inquiry to sales/tech about programmatic PTT API
- Time: 1-2 days for response
- Pros: official, supported protocol
- Cons: may require payment/enterprise licensing

**Option B – Use open-source server (if available)**
- Clone server repo, run locally
- Examine source for API endpoints
- Build client against that
- Pros: free, self-hosted, full control
- Cons: may require server maintenance, limited support

**Option C – Reverse-engineer from Android app**
- Install app, capture traffic with Wireshark/mitmproxy
- Replicate protocol
- Pros: no dependency on Rivivox generosity
- Cons: time-consuming, may violate ToS, brittle

**Option D – Pivot to alternative (Mumble/Telegram/Jami)**
- If Rivivox proves inaccessible, switch to a documented PTT solution
- Mumble has Murmur server + ICE protocol
- Telegram Bot API can send voice messages (near-PTT experience)

## Recommended Path (for 3-day timeline)

1. **First, check for Rivivox GitHub organization** – clone any server repos if public
2. **If public server exists** → proceed with Option B (self-host, inspect code)
3. **If not, email Rivivox sales** quickly to ask about trial API access (Option A)
4. **If no response in 2 days or API requires paid tier** → pivot to Mumble or Telegram (Option D)

Do not spend >12 hours reverse-engineering if no open-source server.

---

**Next actions:**
- [ ] Search GitHub: `git clone https://github.com/rivivox/server` (if exists)
- [ ] If cloned, examine README for API docs
- [ ] If no server, draft email to Rivivox about API trial
- [ ] Meanwhile, start skill skeleton (Task 1.4)
