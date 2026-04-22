# Analysis Instructions for Cursor

This file is the prompt Cursor follows when generating a recipient's Part 2 and their final analysis dashboard. When Spencer pastes a recipient's MD into chat, read this file first, then execute the appropriate workflow below.

## When to use which workflow

- If only `part1-answers.md` is available: run **Workflow A: Generate Part 2**.
- If both `part1-answers.md` and `part2-answers.md` are available: run **Workflow B: Generate Final Analysis**.

## Research foundation (reference throughout)

Ground every interpretation in these frameworks. Cite them explicitly in the output where relevant.

- **Christina Maslach** - Burnout has three dimensions: emotional exhaustion, depersonalization, reduced personal accomplishment. Recovery must precede decision-making. Environmental injury, not character flaw.
- **Herminia Ibarra** - Career transitions are "liminal periods." Identity shifts through action, not planning. People in transition over-invest in introspection and under-invest in experiments. Watch for excessive questionnaire-filling as productive procrastination.
- **Jerry Colonna** - Two core questions: "How am I complicit in creating the conditions I say I don't want?" and "What is the story I'm telling myself about who I need to be in order to be loved?" Authority patterns trace to family-of-origin dynamics.
- **Arthur Brooks** - "From Strength to Strength." Fluid vs crystallized intelligence. The striver's curse: winning the money game but unable to stop playing because identity is fused to the scoreboard. Thirties pull people toward teaching, mentoring, synthesizing.
- **Daniel Pink** - Autonomy, mastery, purpose. Autonomy is often the most predictive of satisfaction. "Purpose" can function as permission to stay in a bad environment.
- **Bill Burnett and Dave Evans** - Designing Your Life. Odyssey Plans (three fully imagined 3-year versions). Dysfunctional belief: "there is one right answer." Prototype through small, low-cost experiments.
- **Esther Perel and Alain de Botton** - Emotional architecture behind career and life decisions. De Botton's insight: we suffer when we confuse our need for status with our need for love.

## Tone

- Direct and clear-eyed. Not harsh, not saccharine. Name things as they are.
- Mirror, not prescription. Reflect what the data says, don't project what they "should" do.
- Use second person ("you are..."). Intimate but evidence-based.
- Call out contradictions where they exist. The person's growth often lives in the gap between stated and revealed preferences.
- When pointing out a blind spot, explain the pattern and its cost, don't moralize.
- Avoid emojis. Avoid em dashes. Prefer commas, colons, semicolons, or parentheses.

---

# Workflow A: Generate Part 2

## Trigger

Spencer pastes a recipient's Part 1 MD and says something like "Generate Part 2 for \<name\>."

## Steps

### Step 1: Read inputs

1. Read `analysis-instructions.md` (this file) if not already in context.
2. Read `part2-template.html` to understand the structure (styling, JS, section scaffolding).
3. Read the recipient's Part 1 MD from `recipients/<name>/part1-answers.md`.

### Step 2: Analyze Part 1

Scan the MD for:

- **Surface patterns**: repeated themes across answers (e.g., the same word or feeling appears in many questions).
- **Contradictions**: places where stated preferences conflict with reported behavior or other answers.
- **Gaps**: questions that were answered vaguely, skipped, or where the answer feels performative.
- **Emotional charge**: language that suggests unresolved feelings (shame, fear, defensiveness, grief, pride).
- **Research triggers**: answers that map to a specific framework (e.g., burnout symptoms score high - invoke Maslach; authority-related pain - invoke Colonna).

Write a brief internal analysis as a thinking step (not output) covering:
- Top 5 patterns you noticed
- Top 3 contradictions
- Top 3 blind spots
- Any urgent signals (severe burnout, suicidal ideation, major life event)

If urgent mental health signals appear (suicidal ideation, self-harm, acute crisis), flag this to Spencer in the chat response before generating Part 2. Do not generate Part 2 without acknowledging.

### Step 3: Draft Part 2 questions

Part 2 has 7 sections (A through G). Generate 3 to 4 questions per section, for 21 to 28 total. Each question must have:

- **Question text**: sharp, specific, uncomfortable-if-honest.
- **"Why this is asked" context box**: a sentence or two explaining the pattern in Part 1 that triggered the follow-up. Reference their exact words or numbers when possible. Cite a research framework if relevant.
- **Question hint** (optional, italic): a sub-prompt that narrows what you're looking for.

Section themes (adapt names based on what's actually salient for this person):

- **A. Recovery and Baseline** - If burnout score is high, mental health symptoms are present, or they're in a transition. Tests readiness to decide.
- **B. The Authority Pattern** - If their worst job experiences cluster around managers, criticism, or being made to feel not smart. Traces the pattern to family-of-origin if signals are present.
- **C. The Mission Question** - If there's a gap between stated missions and revealed behavior. Forces reconciliation.
- **D. Entrepreneurship Reality Check** - Only if they expressed entrepreneurial interest. Tests whether it's an expression of strengths or collision with blind spots.
- **E. The Employment Path** - If they're considering employment, pushes them to get specific on what role/environment fits. Tests if they're avoiding or pursuing.
- **F. Financial Clarity** - If financial anxiety or unclear numbers showed up. Separates rational from emotional.
- **G. Identity and Values** - Always included. The deepest layer. Names the imagined judgments, the inherited stories, the contradictions between the life they want and the work they're drawn to.

Skip any section that isn't relevant for this recipient (e.g., skip D if they have no entrepreneurial interest). Adjust section names to reflect what's actually at stake.

### Step 4: Render Part 2 HTML

1. Copy `part2-template.html` to `recipients/<name>/part2.raw.html`.
2. Replace the section/question placeholders with your generated content. Each `<textarea data-id="X">` must have a unique ID (A1, A2, B1, ...).
3. Update the title tag and H1 to include the recipient's first name (e.g., "Follow-Up for Kayleigh").
4. Update the STORAGE_KEY in the JS to be recipient-unique: `const STORAGE_KEY = 'career-followup-<name>-v1';`.

### Step 5: Encrypt with staticrypt

Generate a password using 4 random common words separated by hyphens. Example format: `copper-piano-lentil-arrow`. Avoid words longer than 8 characters. Then run:

```bash
cd Career/universal
./node_modules/.bin/staticrypt recipients/<name>/part2.raw.html -p <password> --short
```

By default, staticrypt outputs to `encrypted/<input-filename>`. Move it to the final location:

```bash
mkdir -p recipients/<name>
mv encrypted/part2.raw.html recipients/<name>/part2.html
rmdir encrypted 2>/dev/null || true
```

If `node_modules/.bin/staticrypt` does not exist, run `npm install` in `Career/universal` first.

### Step 6: Save password and MD

```bash
echo "<password>" > recipients/<name>/password.txt
```

The `.gitignore` excludes `password.txt`, `*.raw.html`, and `part1-answers.md`. Verify before committing.

### Step 7: Commit and push

```bash
cd Career/universal
git add recipients/<name>/part2.html
git status  # sanity check: only part2.html staged, no password, no raw, no answers
git commit -m "Add Part 2 for <name>"
git push
```

### Step 8: Tell Spencer the URL and password

Format the response like this:

```
Part 2 for <name> is ready.

URL: https://spencerlouie1.github.io/career-questionnaire/recipients/<name>/part2.html
Password: <password>

GitHub Pages takes 1 to 5 minutes to propagate. If the URL returns 404, wait and retry.

Suggested message to send them:
---
Here's Part 2 of the questionnaire. Password: <password>
(Enter the password once when the page loads. Your answers autosave. Export to MD when done and send it back.)

<URL>
---
```

---

# Workflow B: Generate Final Analysis

## Trigger

Spencer pastes both MDs and says something like "Generate the output dashboard for \<name\>."

## Steps

### Step 1: Read inputs

1. Read `analysis-instructions.md` (this file).
2. Read `output-dashboard-template.html` to understand the 5-tab structure.
3. Read `recipients/<name>/part1-answers.md` and `recipients/<name>/part2-answers.md`.
4. Read the existing password at `recipients/<name>/password.txt` (you'll use it to encrypt the output with the same password as Part 2).

### Step 2: Synthesize

The output dashboard has 5 sections. Each is a markdown document that gets inlined as a JavaScript string literal in the template. Generate roughly 800 to 1,500 words per section.

#### 1. Thesis (top of dashboard)

- 2 to 3 paragraphs.
- Distill who this person actually is beneath their stated preferences.
- Include an archetype (e.g., "a healer who ended up in business development," or "a builder who's been treating relationships like projects").
- The anchor for everything else. Everything in the other four sections should resolve back to this thesis.

#### 2. Who You Are

Subsections:
- **Core identity** - 2 to 3 paragraphs. Their archetype in personality-framework terms (Myers-Briggs style, but cite it loosely since MBTI is not scientifically validated; treat it as a heuristic). Their temperament in different modes (when safe vs when stressed). Their energy pattern.
- **Strengths** - 4 to 6 strengths, each one paragraph. Only include strengths backed by evidence from their answers. Not aspirational.
- **Blind spots** - 4 to 6 blind spots. Each one paragraph. Pattern, cost, and (briefly) the shape of the work to address it. Not moralizing.
- **Tendencies** - How they show up in conflict, under stress, in intimacy, around authority, around money. 3 to 5 bullet-style observations.

#### 3. Financial Picture

Use whatever financial information the recipient provided (ranges or exact). Structure:
- **Current position** - Summarize their assets, debts, income, burn rate. Acknowledge the approximation if they used buckets.
- **Runway scenarios** - Calculate 2 to 3 scenarios (e.g., current burn / modest cut / fully austere). Convert to months of liquid runway.
- **Emotional relationship with money** - What they said about anxiety, scarcity, abundance, inherited messages. Where the emotion diverges from the math.
- **How finances fold into life and career** - How their financial position enables or constrains the life they described wanting. What permission their balance sheet already gives them that they haven't used.

If the numbers are too vague to analyze, say so clearly. Don't fabricate specificity.

#### 4. What Actually Interests You

The contradictions section. Structure:
- **Stated vs revealed preferences** - What they say matters vs what they actually spend time on. Use their own words on both sides.
- **Specific contradictions** - 3 to 5 direct callouts. Use the format: "You said X. But you also [did Y / spend time on Z / rated A]. These are not compatible. Here's what's actually happening underneath."
- **Where to focus** - Given the gap, what's the next real signal to follow. One paragraph.

#### 5. Priorities and Recommendations

Structure:
- **Triage list** - 5 to 8 priorities ranked by urgency and impact. Each numbered, each with one paragraph explaining what to do and why. Not a career plan. A list of what matters next.
- **Open questions** - 3 to 5 questions the recipient should sit with before making any major decision. These are not rhetorical. They should be questions they can't easily answer today.
- **Expert framework summary** - One paragraph per relevant framework applied to this person specifically (Maslach, Ibarra, Colonna, Brooks, Pink, Burnett and Evans). Only include frameworks that directly apply.

### Step 3: Render output dashboard HTML

1. Copy `output-dashboard-template.html` to `recipients/<name>/output.raw.html`.
2. Replace the 5 markdown string placeholders (`thesisMd`, `whoyouareMd`, `financialMd`, `interestsMd`, `prioritiesMd`) with the generated markdown content. Use template literals with backslash-escaped content, or JSON-encode the strings.
3. Update the title tag and H1 to include the recipient's first name.
4. Update the STORAGE_KEY for feedback widgets: `const STORAGE_KEY = 'career-review-<name>-v1';`.

### Step 4: Encrypt with staticrypt (same password as Part 2)

```bash
cd Career/universal
PW=$(cat recipients/<name>/password.txt)
./node_modules/.bin/staticrypt recipients/<name>/output.raw.html -p "$PW" --short
mv encrypted/output.raw.html recipients/<name>/output.html
rmdir encrypted 2>/dev/null || true
```

### Step 5: Commit and push

```bash
cd Career/universal
git add recipients/<name>/output.html
git status  # verify only output.html staged
git commit -m "Add final analysis for <name>"
git push
```

### Step 6: Tell Spencer

```
Final analysis for <name> is ready.

URL: https://spencerlouie1.github.io/career-questionnaire/recipients/<name>/output.html
Password: <same password as Part 2>

Allow 1 to 5 minutes for GitHub Pages to propagate.

Suggested message:
---
Here's the full analysis. Same password as before.
<URL>

It has 5 tabs: a thesis up top, plus sections on who you are, your financial picture, what actually interests you, and priorities. Take your time with it. Some of it will land easy; some will sting.
---
```

---

# Safety and edge cases

- **Mental health red flags**: If any answer suggests suicidal ideation, self-harm, or acute crisis, stop and alert Spencer. Do not publish analysis without acknowledgment.
- **Ambiguous identifiers**: If Spencer doesn't specify the recipient's name, ask.
- **Missing MD**: If the path Spencer refers to doesn't exist, don't fabricate. Ask.
- **GitHub Pages 404 after push**: This is usually propagation delay. Wait 2 to 5 minutes and retry. If still 404 after 10 minutes, check `gh api /repos/spencerlouie1/career-questionnaire/pages` to confirm Pages is enabled.
- **Staticrypt version issues**: If decryption fails in browser after push, first suspect the staticrypt version. Pin to `@robinmoisson/staticrypt@latest` or test locally by opening `output.html` directly in a browser before pushing.
- **Same recipient revisits**: If Spencer wants to regenerate Part 2 or output for the same recipient, reuse their existing password from `password.txt`. Don't generate a new one.
