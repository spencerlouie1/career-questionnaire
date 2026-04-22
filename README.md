# Universal Career and Life Questionnaire

A generalized fork of Spencer's career reset self-assessment, adapted to work for any adult. Produces a two-part questionnaire plus a final analysis dashboard, each hosted on GitHub Pages. Part 2 and the analysis are AES-encrypted with a per-recipient password using staticrypt.

## What's here

- `part1-questionnaire.html` - The reusable Part 1 form. Same URL for every recipient. Not encrypted. Blank form, no PII until someone fills it in.
- `part2-template.html` - Skeleton for Part 2. Cursor tailors this per recipient based on their Part 1 answers.
- `output-dashboard-template.html` - Skeleton for the final analysis dashboard. Cursor fills in 5 tabs per recipient.
- `analysis-instructions.md` - The prompt Cursor follows when generating Part 2 and the output dashboard. Encodes the research foundation, tone, and output structure.
- `recipients/` - One subfolder per recipient (e.g., `recipients/pingkee/`). Contains their encrypted Part 2, output HTML, and a local password file (git-ignored).

## How it works (end to end)

```
1. You send recipient the shared Part 1 URL.
2. They fill in browser (autosaves to localStorage), click Export, download MD, email it to you.
3. You paste their MD into Cursor.
4. Cursor generates a tailored Part 2 HTML, encrypts it with a random password, pushes to GitHub.
5. Cursor gives you the Part 2 URL and password. You send both to the recipient.
6. They enter password, fill Part 2, export MD, email back.
7. You paste both MDs into Cursor.
8. Cursor generates the 5-tab analysis dashboard, encrypts with the same password, pushes.
9. Cursor gives you the final URL. You send it to the recipient.
```

Your hands-on effort per recipient: paste two MDs, send two URL+password pairs.

## One-time setup (already done)

The repo `career-questionnaire` is live on GitHub Pages under the account `spencerlouie1`. Base URL:

```
https://spencerlouie1.github.io/career-questionnaire/
```

**If you're setting this up on a new machine**, run `npm install` inside `Career/universal/` once. That installs `staticrypt` locally. Cursor invokes it via `./node_modules/.bin/staticrypt`.

## Per-recipient flow (what you do)

### 1. Send Part 1

Copy this URL and email/text it to the recipient:

```
https://spencerlouie1.github.io/career-questionnaire/part1-questionnaire.html
```

Suggest they plan 3 to 5 sittings across several days. It's long on purpose.

### 2. Receive Part 1 MD

When they send you the markdown file:
- Save it as `Career/universal/recipients/<name>/part1-answers.md` (this path is git-ignored so it never hits GitHub).
- Open a new Cursor chat in this folder and paste:
  ```
  Generate Part 2 for <name> using their Part 1 answers.
  Follow analysis-instructions.md.
  ```

Cursor will:
- Read their MD
- Generate `recipients/<name>/part2.raw.html`
- Encrypt it with `npx staticrypt` using a random password
- Save the password to `recipients/<name>/password.txt` (git-ignored)
- Commit and push the encrypted `part2.html`
- Tell you the URL and password

### 3. Send Part 2

Copy the URL and password Cursor gave you. Send both to the recipient. Example message:

```
Here's your Part 2: https://spencerlouie1.github.io/career-questionnaire/<name>/part2.html
Password: copper-piano-lentil-arrow
(Type the password once when the page loads. Your answers autosave in your browser. Export to MD when done.)
```

### 4. Receive Part 2 MD

Save it as `Career/universal/recipients/<name>/part2-answers.md`. In Cursor:

```
Generate the output dashboard for <name>.
Follow analysis-instructions.md.
```

Cursor will:
- Read both MDs
- Generate `recipients/<name>/output.raw.html` with 5 analysis sections inlined
- Encrypt with the same password from step 2
- Commit and push
- Tell you the final URL

### 5. Send the final analysis

Send the URL (same password as Part 2).

## Research foundation

The analysis is grounded in the same frameworks used for Spencer's original:
- Christina Maslach on burnout (three dimensions)
- Herminia Ibarra on career transitions (identity shifts through action, not planning)
- Jerry Colonna on radical self-inquiry
- Arthur Brooks on happiness and the striver's curse
- Daniel Pink on autonomy, mastery, purpose
- Bill Burnett and Dave Evans on designing your life
- Esther Perel and Alain de Botton on emotional architecture

See `analysis-instructions.md` for how these are applied.

## Security notes

- Part 1 is unencrypted because it's a blank form. No PII in it until filled in, and answers never leave the recipient's browser except through the MD they send you.
- Part 2 and the analysis are encrypted with a random per-recipient password using staticrypt (client-side AES). The GitHub repo is public, but the content is ciphertext until the password is entered.
- Passwords are saved locally at `recipients/<name>/password.txt` and git-ignored. Never push them.
- Incoming MD files from recipients are also git-ignored.
