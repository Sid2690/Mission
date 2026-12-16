# RULES — every application (letter / CV / SoP / research statement)

Reference for every task. Follow in order.

## 1. STUDY FIRST (before any writing)
- Read the full posting: degree requirements, skills, deadline, exact document list, application method, contact person, reference/contract number.
- Study the professor/group: recent papers — fetch the actual abstracts/pages (arXiv, official publication lists, ResearchGate) and verify titles, authors, venues and numbers AT THE SOURCE. Never trust search snippets alone.
- If the position is tied to a funded project: find the project itself (CORDIS/ERC/DFK/Institution pages, grant proposal if public) and use its real aims and wording.
- Collect how the applicant's record maps to the requirements — including honest gaps.

## 2. FACT-CHECK THE APPLICANT
- Read all the documents in this repo before naming any paper, role, date, skill or number of the applicant.
- His locked claims stand as written; never invent or upgrade anything.

## 3. WRITE IN HIS VOICE
- Check the cover letters/application letters in this which give you idea about the tone and style.
- Simple Indian English, Class-12 tone, humane. No corporate/AI buzzwords, no polished consultancy prose.
- Never open "I am writing to apply"; start "I am Sidharth…".
- BANNED PHRASES (never use): "What stayed with me" (and similar formulaic openers). and avoid combining two sentences and connecting with ;
- No em dashes anywhere (en dashes in date ranges OK).
- Only sentence allowed for flexibility: "The starting date is flexible from my side."
- No teaching percentages; no grades on application CVs; degree line "Major in Physics, Minor in Data Science" (no bracket).
- Letters: no private GitHub, no CUDA/Multi-GPU DDP, no "fractal", no FastCycle/540-step, "Chebyshev KAN" = "350+ citations", KAN only as "a more interpretable multilayer-perceptron-like architecture". and use a bit abstract wording (u might see in the application letter for kth intro part, like that)
- Dictated text: clean rough dictation (incl. profanity) into plain language; keep his substance and sequence. Text he pasted himself: grammar-only, never rewrite/restructure.
- Engage the professor's real, verified recent work — respectfully; never write as if questioning/criticising their work.
- Close with the attachments actually required by that ad (never say a letter attaches itself), his talk-to-you line where fitting.
- DO NOT reuse the same letter skeleton everywhere: every letter gets its own structure, opening, paragraph order and angle built around THAT posting. No recycled blocks (degree story, project lists, learning-method line, close) appearing verbatim across applications.

## 4. CHECK AFTER WRITING (mandatory — PDF, not .tex)
- Re-read the whole finished document AS A READER: logic, nonsense, circular statements (e.g. a motivation letter must NOT say "I have attached my motivation letter"), wrong addressee, self-contradiction.
- Verify every external claim in the PDF text: paper titles, venues, numbers, dates, names (grep against what was verified at source).
- Check: exact page count the ad requires; banned words (writing to apply, literally, passionate, leverage, toefl/ielts, synerg, breakthrough); em dashes; lowercase "i"; LaTeX warnings/overfull; grades absent from CVs.
- Use `pdftotext` phrase checks (pipe through `tr '\n' ' '` and `tr '\f' ' '`; grep case-sensitive; match ’ not ' for extracted quotes).
- Only present after every check passes; flag to the user anything odd found in the posting itself (expired status, passed deadline, hidden requirements).

## 5. OUTPUT
- One folder per application: `/home/user/<org>_<year>_<topic>/` with `motivation_letter/cover_letter/research_statement.{tex,txt,pdf}` + `cv_<org>.{tex,pdf}` as required by the ad.
- CV = master (`main_cv/main.tex`) minus the three grades unless the user says otherwise.
