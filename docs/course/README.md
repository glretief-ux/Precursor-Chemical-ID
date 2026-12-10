# Precursor Chemicals course (EN / FR)

Open `index.html` (published at `.../Precursor-Chemical-ID/course/`, bilingual; add `#en` or `#fr`). Single-language versions: `course/en/` and `course/fr/`. Videos only: `videos/`.

## Trainers: links and results
The course opens **blank for every visitor** (nothing is remembered on the device).
1. Open `course/trainer.html`, enter your e-mail address and copy your links (English, French or bilingual). Each link ends with `?t=your@email`.
2. Send that link to your participants. When they finish, the button "Send my result to my trainer" opens an e-mail to you with their name, score, pass/fail and date. The participant presses Send in their own mail app.
3. Results are e-mailed automatically to the course owner through formsubmit.co, using a private id (`relayId` in `config.js`) so the real address is not in the repo. This sends learner names and scores through that third party. To change the destination, activate a new address at formsubmit.co and replace `relayId`.

## Collecting results in a sheet (optional, Google Form)
1. Create a Google Form with short-answer questions: Name, Trainer, Language, Score, Passed, Date (optional: Best score, Out of).
2. In the Form menu choose "Get pre-filled link", fill each question with a sample, and copy the link. It contains `entry.NNN=` ids.
3. Put the Form address (replace `viewform` with `formResponse`) in `config.js` as `formUrl`, and the entry ids under `fields`.
4. Open the Form's Responses tab, link it to a Google Sheet, and share that Sheet with the trainers.

Without a Form, learners get a button to copy their result (or email it if `mailto` is set in `config.js`).

## Trainer copy
When a participant opens a link made with `course/trainer.html` (it carries `?t=trainer-email`), each finished result is emailed to the owner's private relay and also copied (cc) to that trainer. Without `?t=` only the owner receives it. The trainer address is visible in the link.

## Expanded programme (Dec 2026)

The course now has 23 lessons (about 150 minutes): the original 11 plus 12 new ones covering the global picture, institutions and tools, reading paperwork, packaging and markings, inspection, safe handling and evidence, risk profiling, clandestine labs and concealment (two embedded training videos), investigation and prosecution, case studies, and a searchable glossary with a printable checklist. It has 4 scenarios and a 24-question final assessment (pass mark 17). Photos are in `img/` (Unsplash, credited under each picture). Same registration, certificate and result-email flow as before.
