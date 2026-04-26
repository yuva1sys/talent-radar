# TalentRadar — AI-Powered Talent Scouting & Engagement Agent

> Catalyst Hackathon 2026 Submission

## Live Demo
🚀 https://talent-radar-theta.vercel.app

---

## Demo Video
📹 https://www.loom.com/share/06f4737eccb541ae9b7cbea54bc3e763

---

## What It Does

TalentRadar is a 4-stage AI recruiting agent:

1. **JD Parsing** — Extracts skills, seniority, location, experience from a raw job description
2. **Candidate Matching** — Scores 12 candidate profiles with explainability (matched/missing skills + reason)
3. **Conversational Outreach** — Simulates realistic recruiter–candidate chat to assess genuine interest
4. **Ranked Shortlist** — Combines Match Score + Interest Score into a final ranked table

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    TalentRadar                      │
│                                                     │
│  ┌─────────────┐                                    │
│  │  JD Input   │  Recruiter pastes raw JD text      │
│  └──────┬──────┘                                    │
│         ▼                                           │
│  ┌─────────────────────────────────────────────┐   │
│  │  Stage 1 — JD Parser                        │   │
│  │  Extracts: title, skills[], seniority,      │   │
│  │  yearsExp, location                         │   │
│  └──────────────────────┬──────────────────────┘   │
│                         ▼                           │
│  ┌─────────────────────────────────────────────┐   │
│  │  Stage 2 — Candidate Matcher                │   │
│  │  Scores 12 profiles → Match Score (0-100)   │   │
│  │  + matchedSkills[] + missingSkills[]        │   │
│  │  + human-readable reason                    │   │
│  └──────────────────────┬──────────────────────┘   │
│                         ▼                           │
│  ┌─────────────────────────────────────────────┐   │
│  │  Stage 3 — Chat Outreach (Top 5 only)       │   │
│  │  Simulates recruiter-candidate conversation │   │
│  │  → Interest Score (0-100) + reason          │   │
│  └──────────────────────┬──────────────────────┘   │
│                         ▼                           │
│  ┌─────────────────────────────────────────────┐   │
│  │  Stage 4 — Scoring Engine                   │   │
│  │  Combined = (Match × 0.60) + (Interest × 0.40)  │
│  │  → Sorted ranked shortlist                  │   │
│  └─────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

See `architecture.html` for the full visual diagram.

---

## Scoring Logic

### Match Score (0–100)
| Factor | Weight |
|--------|--------|
| Skills overlap | 50% |
| Years of experience | 30% |
| Seniority fit | 20% |

### Interest Score (0–100)
Derived from simulated conversation:
| Factor | Weight |
|--------|--------|
| Enthusiasm & tone | 35% |
| Availability / notice period | 30% |
| Role alignment | 20% |
| Salary expectations fit | 15% |

### Combined Score
```
Combined = (Match Score × 0.60) + (Interest Score × 0.40)
```

Match is weighted higher because skill fit is the baseline. But genuine interest significantly impacts ranking — a highly interested candidate often outperforms a passive perfect-match candidate.

---

## Sample Input

```
Senior React Developer — Remote / Bangalore

We're a fast-growing B2B SaaS startup looking for an experienced React developer.

Requirements:
• 4+ years with React and TypeScript
• State management (Redux, Zustand)
• Node.js backend experience
• GraphQL or REST APIs
• AWS cloud services
• Jest/RTL testing

Compensation: ₹25–38 LPA
Location: Remote-first, optional Bangalore office
```

---

## Sample Output

### Parsed JD
```json
{
  "title": "Senior React Developer",
  "seniority": "Senior",
  "yearsExp": 4,
  "location": "Remote / Bangalore",
  "skills": ["React", "TypeScript", "Node.js", "GraphQL", "AWS", "Jest", "Redux"]
}
```

### Candidate Scoring
```json
{
  "name": "Kavya Reddy",
  "matchScore": 85,
  "matchedSkills": ["React", "TypeScript", "Node.js", "Jest", "Redux"],
  "missingSkills": ["GraphQL", "AWS"],
  "matchReason": "Strong React & TypeScript skills, 4 years experience matches perfectly. Immediate joiner is a major plus."
}
```

### Simulated Chat (Interest Assessment)
```
Recruiter: Hello Kavya! Your profile is a strong match for our Senior React Developer role — remote-first, 25-38 LPA. Are you currently exploring?

Kavya: Yes! I've been actively looking for 2 weeks. Remote-first is exactly what I want and the stack sounds perfect.

Recruiter: Wonderful! When can you start if selected?

Kavya: Immediately — I've served my notice already. Very motivated to get started!

→ Interest Score: 95% — Highly enthusiastic, actively looking, immediate joiner
```

### Final Ranked Shortlist

| # | Candidate | Match | Interest | Combined | Notice |
|---|-----------|-------|----------|----------|--------|
| 1 | Kavya Reddy | 85% | 95% | 89 | Immediate |
| 2 | Priya Sharma | 92% | 82% | 88 | 30 days |
| 3 | Arjun Mehta | 78% | 88% | 82 | Immediate |
| 4 | Divya Krishnan | 65% | 85% | 73 | Immediate |
| 5 | Rahul Nair | 48% | 35% | 43 | 90 days |

---

## Supported JD Types
The agent supports 3 job profiles:
- ⚛ Senior React Developer
- 🤖 Data Scientist
- ☁ DevOps Engineer

---

## Local Setup
No install needed! Just open `index.html` in any browser by double-clicking it.

---

## Tech Stack
| Layer | Technology |
|-------|-----------|
| Frontend | Pure HTML, CSS, JavaScript |
| AI Logic | Simulated (Claude AI architecture) |
| Candidate DB | Mock JSON (12 profiles) |
| Hosting | Vercel |

---

## Files
```
talent-radar/
├── index.html        ← Main app (open this!)
├── architecture.html ← Architecture diagram + sample I/O
└── README.md         ← This file
```
