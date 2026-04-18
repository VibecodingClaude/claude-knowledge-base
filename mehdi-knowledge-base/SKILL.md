---
name: mehdi-knowledge-base
description: Complete unified knowledge base for AI content creation, video production, and advanced prompting. Reference all formations, tips, and guides on AI influencer creation (Flow, VEO 3.1, Beacon), Remotion video coding, Claude Remote Control mobile automation, CODVYN integrated build stack, Graphify knowledge graphs, Claude Managed Agents (20 use cases), UGC prompt templates, and professional prompting best practices. Always consult this skill whenever the user mentions: influencer AI, video generation, Flow/VEO, Remotion, Remote Control, formations, tips, guides, CODVYN stack, Graphify analysis, Managed Agents, UGC content, or prompting techniques. Use this skill as the single source of truth for all knowledge and methodologies.
type: reference
tags: [knowledge-base, formations, tips, ai-influencer, video-generation, prompting, remote-control, codvyn, graphify, managed-agents]
---

# Mehdi's Unified Knowledge Base

## 📚 Complete Reference System (24/7 Active)

This is your centralized knowledge base containing ALL formations, tips, prompts, guides, and educational content. Instantly accessible across all projects.

---

## 📋 TABLE DES MATIÈRES

1. **User Profile** — Your role, interests, and working style
2. **Higgsfield Soul 2** — Motion blur portrait prompt (cinematic)
3. **Claude Remote Control** — Mobile automation guide (pilote Claude depuis téléphone)
4. **CODVYN Stack** — Integrated build system (Antigravity + Claude Code + Pencil)
5. **Graphify** — Knowledge graph builder for codebases
6. **Claude Managed Agents** — 20 production-ready automation cases
7. **UGC Prompts** — Nano Banana Pro user-generated content templates
8. **Remotion** — Video creation with code (JavaScript/React)
9. **Formation Influenceur IA** — Complete system: creation → animation → monetization
10. **Claude Prompting Guide** — Advanced prompting best practices

---

## 👤 USER PROFILE

**Name:** Mehdi  
**Email:** oznprod6@gmail.com

**Interests & Skills:**
- Advanced IA prompts (Higgsfield, génération vidéo/image)
- Visual editing and creative content
- Instagram/social media focus
- Continuous learning on modern IA tools

**Working Style:**
- Requires complete memorization of all provided content
- Wants cross-project accessibility of tips and formations
- Uses CLAUDE.md as single source of truth globally
- Expects all formations auto-active 24/7

---

## 🎬 HIGGSFIELD SOUL 2 - MOTION BLUR PORTRAIT

### Prompt Complet

```
A straight-on, waist-up portrait captures a young adult Black man in his mid to late twenties with
model-sharp facial features, styled in a high-contrast striped jacket with a glossy sheen, standing
against a deep, blue-tinted background. The subject is rendered with heavy motion blur, creating a
repeating double-vision effect as if the man is moving his hands and upper body side to side,
resulting in smeared outlines and duplicated facial features. The shot decorates his jewelry—
gleaming metallic chains with distinct highlights and a chunky bracelet—visibly catching the
available light. Colored lighting introduces soft, luminous teal highlights in the shadows and a
gentle, warm glow along one side of his face, creating specular highlights and subtle rim effects.
The image employs deep jewel tones—predominantly navy and teal, accented by stark white and
metallic hues—and features a digital photographic aesthetic with stylized motion blur produced by a
slow shutter speed. The focus is intentionally blurred throughout, negating clarity and conveying a
surreal, ghostly mood imbued with dreamlike motion and introspection.
```

### Color Palette
`["#0b0a07", "#062444", "#0a1a32", "#113e4f", "#112b49", "#113348", "#0e121c", "#3d6776", "#2d515f"]`

### Key Elements
- **Subject:** Young adult Black man, mid-late 20s, model-sharp features
- **Clothing:** High-contrast striped jacket, glossy sheen
- **Background:** Deep blue-tinted
- **Effect:** Heavy motion blur with double-vision ghosting
- **Accessories:** Metallic chains, chunky bracelet
- **Lighting:** Teal highlights in shadows, warm glow on face, rim effects
- **Mood:** Surreal, ghostly, dreamlike, introspective

---

## 📱 CLAUDE REMOTE CONTROL GUIDE

### Le Principe
Transform phone into remote control for IA agent on computer. Files stay local, zero cloud.

**Key Difference:**
| Aspect | Cloud | Remote Control |
|--------|-------|----------------|
| Files stay local | ❌ | ✅ |
| Permanent control | ❌ | ✅ |
| Local tool access | ❌ | ✅ |
| Auto-reconnect (WiFi/sleep) | ❌ | ✅ |
| Launch at desk, continue outside | ❌ | ✅ |

### Installation (3 étapes)

**Pré-requis:**
- Claude Code installé (`brew install claude-code`)
- Claude Pro (20$/mois) ou Max subscription
- Claude app mobile (iOS/Android) ou navigateur web

**Étape 1: Lancer Remote Control**
```bash
$ claude remote-control
```
→ QR code + session URL s'affichent  
→ Agent prêt à recevoir commandes

**Étape 2: Connecter le téléphone**
- QR Code: Appuyez Espace, scannez
- URL: Copiez l'URL depuis terminal
- App Claude: Sessions actives affichent point vert

**Étape 3: Donner des tâches**
Tapez depuis téléphone → agent exécute sur ordinateur en temps réel

### Ce que tu peux automatiser
- Recherches et synthèses sauvegardées
- Créer/modifier documents, tableurs, présentations
- Organiser et gérer fichiers
- Construire automatisations et workflows
- Gérer projets, mettre à jour bases données
- Générer contenu, rapports, livrables en déplacement

### Rendre mobile une session existante
```bash
$ /rc
```
→ Session passe en mode mobile  
→ Historique conversation préservé  
→ Utilisez `/rename` avant pour nommer facilement

### Points de vigilance
- ⚠️ **Ordinateur doit rester allumé** (veille suffit, reconnexion auto)
- ⚠️ **URLs de session = mots de passe** — ne partagez pas
- ⚠️ **Une seule connexion distante par session**
- ⚠️ **~10 min de coupure réseau = timeout**

### Commandes clés
- `claude remote-control` — Lancer
- `/rc` — Rendre mobile une session existante
- `/rename` — Renommer une session
- `/config` — Accéder à config

---

## 🏗️ CODVYN INTEGRATED BUILD STACK 2026

**Stack:** Antigravity (IDE) + Claude Code (generation) + Pencil (design)  
**Concept:** Full-cycle product execution in single workspace — plan, design, code, ship without context switching

### Key Tools

| Tool | Role | Model |
|------|------|-------|
| **Google Antigravity** | Base IDE + agent orchestration | Gemini 3 Pro / Claude Sonnet 4.5 |
| **Claude Code** | AI code generation + multi-file editing | Claude Sonnet 4.5 / Opus 4.5 |
| **Pencil (pencil.dev)** | In-IDE vector design with code export | Claude Code via MCP |

### Benefits
- ✅ No context switching between design/planning/coding
- ✅ AI assistance at every pipeline stage
- ✅ Design files stored as versioned code artifacts in Git
- ✅ Reduced handoff overhead
- ✅ Full pipeline visible from one IDE

### Installation (4 étapes)

**1. Install Google Antigravity IDE**
- Download from official site (macOS, Windows, Linux)
- Sign in with Google account

**2. Install Node.js**
- nodejs.org → version **LTS**
- Verify: `node --version`

**3. Install Claude Code CLI**
```bash
npm install -g @anthropic-ai/claude-code
```

**4. Install Pencil Extension**
- Open Extensions in Antigravity (Ctrl+Shift+X)
- Search "Pencil" by pencil.dev
- If missing, download VSIX manually

### Workflow Execution

**1. Architecture Planning** (Antigravity Plan mode)
- Describe product in natural language
- Agent produces folder structure, tech stack, dependencies
- Review and approve, capture in CLAUDE.md

**2. UI Sketching** (Pencil canvas)
- Sketch main screens, layouts, components
- Use sticky notes for code generation instructions
- .pen files tracked in Git

**3. Code Generation** (Claude Code)
- Reference .pen designs + CLAUDE.md
- Ask Claude to implement specific components
- Review inline diffs, approve changes

**4. Iteration & Refactor**
- Multi-file editing capability
- Use terminal output via `@terminal:name`
- Context rewind with Escape x2

**5. Testing & Verification**
- Generate tests referencing acceptance criteria
- Automated visual verification in Antigravity browser

**6. Deployment**
- Claude Code handles deployment scripting
- Write commits, create PRs with auto-generated descriptions

---

## 🔗 GRAPHIFY - KNOWLEDGE GRAPH BUILDER

**Repo:** https://github.com/safishamsi/graphify  
**Package:** `pip install graphifyy` (official)  
**Author:** Safi Shamsi

### What is Graphify?

AI skill that transforms any folder (codebase, notes, papers, mixed content) into a knowledge graph.

**Core Promise:** Understand codebase faster. Find the "why" behind architectural decisions.

### Installation by Platform

```bash
pip install graphifyy
graphify install                          # Claude Code (auto-detect OS)
graphify install --platform windows       # Windows explicit
graphify install --platform codex         # Codex
graphify install --platform antigravity   # Google Antigravity
# ... etc for other platforms
```

### Usage

```bash
/graphify .                              # run on current directory
/graphify ./raw --mode deep              # aggressive INFERRED edge extraction
/graphify ./raw --update                 # re-extract changed files only
/graphify ./raw --obsidian               # generate Obsidian vault
/graphify ./raw --watch                  # auto-sync as files change
```

### Querying

```bash
graphify query "what connects attention to optimizer?"
graphify path "NodeA" "NodeB"            # shortest path
graphify explain "Concept"                # plain-language explanation
```

### Outputs
- **graph.html** — Interactive graph (open in browser)
- **GRAPH_REPORT.md** — One-page summary
- **graph.json** — Persistent graph (queryable)
- **cache/** — SHA256 cache (re-runs instant)

---

## 🤖 CLAUDE MANAGED AGENTS - 20 USE CASES

**Concept:** Agents configured once, run 24/7 on Anthropic servers. Zero code, OAuth setup only.

### Key Features
- ✅ **Zéro code** — Describe in natural language
- ✅ **Zéro clés API** — OAuth simple
- ✅ **Tourne 24h/24** — Même ordi éteint
- ✅ **~0.08$/heure** + usage Claude normal

### The 20 Agents

1. **Briefing Matin** — 6h daily, calendar + emails + news
2. **Tri Boite Mail** — 2-3h, classify + draft replies
3. **Prep Réunion** — 30min before, research contact + brief
4. **Suivi Post-Réunion** — After end, thank yous + tasks + reminders
5. **Support 24/7** — Continuous, answer simple questions
6. **Chasseur Prospects** — Daily, find ICP + enrich CRM
7. **Relance Factures** — Every 3d, unpaid alerts + escalation
8. **Veille Concurrentielle** — Monday, competitor scrape
9. **Surveillance Commentaires** — Hourly, monitor + reply
10. **Suivi Avis** — Daily, Google Business/Yelp reviews
11. **Rapport Perf** — Friday, stats + trends
12. **Suivi Abonnements** — Weekly, scan bills + alerts
13. **Scanner Emplois** — Daily, top 5 offers
14. **Alerte Baisse Prix** — Daily, price drops
15. **Alerte Expiration** — Weekly, contract deadlines 30/14/7d before
16. **Catégorisation Dépenses** — Each evening, transactions → report
17. **Restockage Inventaire** — Daily, low stock alerts + orders
18. **Pipeline Rendez-vous** — On bookings, confirm + reminder 1h before
19. **Brief Secteur** — Sunday evening, industry top 10
20. **Présélection Candidatures** — Daily, evaluate CVs + top 3

### Cost & Implementation
- ~0.08$/heure runtime
- Plus usage Claude API normal
- Setup once, runs forever
- Zero maintenance

---

## 🎬 UGC PROMPTS - NANO BANANA PRO

**Source:** Yanis BKL UGC Templates  
**Product:** Nano Banana Pro (Skincare)  
**Type:** User-Generated Content

### Key UGC Elements (ALL prompts)
- ✅ Real bedroom environment (not studio)
- ✅ Natural lighting (morning/window)
- ✅ Casual clothing
- ✅ Handheld/phone camera aesthetic
- ✅ Slight imperfections (messy background, natural skin)
- ✅ Authentic emotions + genuine expressions
- ✅ Product clearly visible
- ✅ Relatable, not polished/professional

**Bonus:** Shot on iPhone, handheld feel, slight motion blur, natural lighting, authentic imperfections, NOT cinematic.

### 10 Video Types

1. **Skincare Anti-âge/Glow** — Woman in bedroom, morning light, showing product confidently
2. **Routine Beauté Face Cam** — Casual selfie-style, applying product, personal space
3. **Fitness/Transformation** — Post-workout setting, slightly sweaty, holding product
4. **Problème → Solution** — Bathroom setting, sitting, honest personal experience
5. **Unboxing** — Opening package on bed, smiling, cozy lighting
6. **Créatrice Contenu** — Bedroom filming setup, ring light visible, presenting product
7. **Bien-être/Détente** — Calm environment, peaceful self-care vibe
8. **Face Caméra Storytelling** — Direct camera talk, bedroom, genuine expression
9. **Avant/Après Implicite** — Confident smile, suggests transformation naturally
10. **Témoignage Review** — Review-style scene, authentic customer vibe

---

## 🎥 REMOTION - VIDEO CREATION WITH CODE

**Type:** Video automation tool  
**Concept:** Create videos programmatically with JavaScript/TypeScript + React

### What is Remotion?

Create videos with **code** instead of manual editing in Premiere/DaVinci.

**Analogy:** Recipe in cooking. Write once, generate 100 videos with different content.

### What You Can Do
- 🎬 Animated intros with logo
- 📱 Produce TikTok/Reels shorts in bulk
- ✍️ Animate text (typewriter effect)
- 📊 Data visualization videos
- 📺 Lower-thirds for streams/podcasts
- 📖 Auto-generate Instagram stories

### Installation (4 étapes)

**1. Install Node.js**
- nodejs.org → version **LTS**
- Verify: `node --version`

**2. Install VS Code (optional)**
- code.visualstudio.com

**3. Install Claude Code CLI**
```powershell
npm install -g @anthropic-ai/claude-code
```

**4. Ready to create videos!**

### Workflow: Remotion + Claude Code

1. **Describe your video in French**
   ```
   Je veux une vidéo TikTok 15 sec.
   - Fond noir
   - Texte blanc qui apparaît lettre par lettre
   - À 8 sec, zoom vers le texte
   - À 12 sec, CTA rouge
   ```

2. **Claude writes all the code**

3. **Preview in browser**

4. **Correct if needed**

5. **Export to MP4**

---

## 🎓 FORMATION COMPLÈTE - INFLUENCEUR IA A-Z

### PARTIE 1: CREATE (IMAGES STATIQUES)

**Platform:** Flow (labs.google/flow)  
**Model:** Nano Banana Pro (gratuit)

#### Setup
1. Flow → Google account
2. New project
3. Config: 9:16 (vertical), x2 generations, Nano Banana Pro

#### Method: Avatar + Elements

**Moodboard (Pinterest/Google):**
- Base character (cagoule, masque, capuche)
- Top (veste, hoodie, doudoune)
- Bottom (cargo, jean, jogging)
- Shoes
- Accessories (lunettes, bijoux, casquette)

**Flow Referencing Technique:**
```
@image1 Keep the person exactly the same, replace the pants with the 
cargo pants from @image2, replace the shoes with the red and white 
Nike Dunk Low from @image3, same background, photorealistic, natural grain
```

**Progression:**
- Step 1: Cargo pants + shoes
- Step 2: Red puffer jacket
- Step 3: Red cagoule
- Step 4: Chrome spike sunglasses

**Key:** Each step references previous generated image + ONE new element

---

### PARTIE 2: ANIMATE (VIDÉOS)

**Platform:** Flow (labs.google/flow)  
**Model:** VEO 3.1 Light ou Fast

#### Coûts
- **VEO 3.1 Light:** 10 crédits/video
- **Google AI Pro:** 21.99€/month = 1000 crédits = **1000 videos/month**
- **Hack:** New account end of month for free loop

#### Workflow

1. **Préparer scène vidéo** — Clean base photo, well-framed
2. **Configurer options** — Format 9:16, x2 générations, VEO 3.1 Light/Fast
3. **Générer prompt avec IA:**
   ```
   Ask ChatGPT/Claude:
   "Je veux animer une vidéo avec VEO 3.1. Mon influenceur IA 
   est assis dans les escaliers du métro parisien et parle à la 
   caméra comme un rappeur. Génère un prompt optimisé pour VEO 3.1 
   en anglais, cinématique, ultra réaliste."
   ```
4. **Glisser photo de base** dans champ "Début"
5. **Lancer génération**

#### Points Critiques
- ✅ **ALWAYS include:** "no text no captions no overlays no watermarks"
- ✅ **Max 2-3 actions** simultanées
- ✅ **Préciser l'ambiance lumineuse**
- ✅ **Change ONE element only** si ça ne convient pas

---

### PARTIE 3: CREATE VIRAL CONTENT

#### The Key Principle
On social, content that surprises performs. Your AI influencer = massive advantage (unexpected).

#### Exact Workflow (5 étapes)

1. **Choose strong scene** — Iconic locations, sharp ambiance, strong contrasts
2. **Generate base photo with Flow**
3. **Animate with VEO 3.1 Fast** — Subtle natural movement
4. **Add text hook** — 3 first seconds = crucial, short + direct + tension
5. **Post regularly** — 1 video/day > 3 videos/week (algorithm rewards consistency)

---

### PARTIE 4: MONETIZE

#### What You Can Do
- Guide with **complete resale rights**
- Resell unlimited times = keep 100% profits
- No commission, hidden fees, or permission needed

#### Simple Strategy
1. Create videos about AI influencers on social
2. Talk about opportunity, show results
3. Route followers to guide

#### Sell on Beacon (10 minutes)

**Step 1:** beacon.ai → Free account  
**Step 2:** "New Product" → "Digital Download"  
**Step 3:** Upload banner (included)  
**Step 4:** Title + description  
**Step 5:** Price 7€-15€ (low ticket ideal)  
**Step 6:** Upload files  
**Step 7:** Copy link → Your sales link

#### Niches & Products

| Niche | Influencer Talks About | You Sell |
|-------|------------------------|----------|
| **Finance & Trading** | Trading, crypto, investing, freedom | Ebook "10 règles d'or trader", templates |
| **Make Money Online** | Passive income, side hustle, business | Ebook "500€/mois depuis téléphone" |
| **Personal Development** | Productivity, mindset, discipline | Ebook "Routine ultra-performants" |
| **Fitness & Nutrition** | Exercises, transformations, nutrition | 8-week program, recipe pack |
| **Productivity & Excel** | Excel tips, shortcuts, formulas | Ebook "50 astuces Excel", templates |
| **Wellness & Health** | Sleep, stress, meditation, plants | Guide "Dors mieux 7 jours" |
| **Relationships & Dating** | Confidence, communication, relations | Ebook "Devenir magnétique" |

#### Math Finale
- **10 000 views/month**
- Product at 9€
- 1% conversion
- = **100€ passif sans rien faire**

#### The Secret: COHERENCE
- Influencer + Product = **SAME PERSON**
- Alignment = automatic conversion
- Example: If influencer talks beginner trading → product solves problem #1

---

### BONUS: BRAND VISUALS WITH AI INFLUENCER

#### Step 1: Find your influencer
- pinterest.com → "instagram influencer aesthetic"
- Sharp photo, well-lit, face/3/4
- Avoid: Blurry, sunglasses, profile, other people

#### Step 2: Choose product
- Google Images → "brand name + product shot"
- Brands that work: Starbucks, Coca-Cola, Red Bull, Apple

#### Step 3: Imagine scene
- Where? (piscine, café, plage, appartement)
- What ambiance? (dorée, moderne, minimaliste)
- How holding product?

#### Step 4: Generate prompt with AI
```
Je veux générer une photo Nano Banana. Mon influenceuse brune 
tient gobelet Starbucks au bord piscine Bali. @image1 = visage, 
@image2 = produit. Génère prompt optimisé, anglais, ultra réaliste, 
style lifestyle Instagram.
```

#### Step 5: Upload + Generate
- Nano Banana Pro in Flow
- Format 9:16, x2 generations
- Upload @image1 (face), @image2 (product) in order

---

## 📚 CLAUDE PROMPTING GUIDE - BEST PRACTICES

### 6 Principes Fondamentaux

1. **Be clear & specific** — Details + context + steps
2. **Use examples** — Show format/style you want
3. **Encourage reasoning** — "Think step by step", "Explain your reasoning"
4. **Iterative refinement** — "Adjust X toward Y", "But more Z"
5. **Exploit my knowledge** — Provide context for targeted response
6. **Role-playing** — I take specific role for nuance

### Par Contexte

#### Content Creation
- **Specify audience** → NOT "Write an article", BUT "For tech entrepreneurs, 2000 words, casual tone"
- **Define tone** → Professional? Humorous? Urgent?
- **Define structure** → Outline, sections, expected format

#### Document Q&A
- **Use doc names** → "In report Q2_2023..."
- **Precise questions** → NOT "Summarize", BUT "What are 3 key points on AI?"
- **Ask for citations** → "Quote relevant pages"

#### Data Analysis
- **Precise format** → Table, bullets, charts
- **Key metrics** → "Total sales per quarter, top product, growth region"
- **Visualizations** → Suggest appropriate chart types

#### Brainstorming
- **Number of ideas** → "10 team-building activities"
- **Categorization** → "Class by: icebreakers, communication, problem-solving"
- **Structured format** → Lists, tables, numbering

### Anti-Patterns To Avoid
❌ Vague ("Help me with...")  
❌ No context  
❌ Expected structure not clear  
❌ No indication of uncertainties

### Key Examples

**Bad:** "Aide-moi avec une marketing strategy"  
**Good:** "Développe stratégie marketing pour nouveau smartphone eco-friendly, audience millennials/Gen Z. Inclus: Market Analysis, Target Persona, Marketing Mix, Content Strategy, KPIs"

**Bad:** "Analyse ce rapport financier"  
**Good:** "Analyse Q2_2023 en tant que CFO pour board. Structure: Executive Summary, Financial Performance, KPIs (tableau), Segment Analysis, Risk Assessment, Recommandations stratégiques"

---

## 🔄 HOW TO USE THIS SKILL

This skill is your **reference library**. Whenever you:
- Need a prompt or template
- Want to review a formation
- Need to reference a guide or case study
- Need implementation details on any topic

**Just ask for it directly:**
```
"Donne-moi le prompt Higgsfield complet"
"Comment je configure Remote Control?"
"Quels sont les 20 agents managés à déployer?"
"Explique-moi la Formation Influenceur IA étape par étape"
```

Everything is here. Everything stays active. Everything is accessible 24/7.

---

**Last synced:** 2026-04-17  
**Status:** ✅ Complete unified knowledge base — all formations, tips, guides, and prompts consolidated into single accessible reference skill

**Total sections:** 10 major areas  
**Total content:** Complete end-to-end system for AI influencer creation, video production, and advanced techniques
