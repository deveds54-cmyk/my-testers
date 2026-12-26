# Mission: test DerDieDas as a real new learner

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use the test address pattern
  given in your persona (`email`), or `success+<persona>@simulator.amazonses.com`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (another e-mail such as `<persona>@example.com`,
  all lower case, a longer password, scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 45 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## The app: DerDieDas
German article and case learning app, learners A1 to C1. No login, works offline.
App languages: English, Spanish, French, Turkish, Ukrainian, Arabic (right to left;
German words and sentences stay left to right). First launch: choose a language,
then short intro cards you can skip.

## What to check (your persona's `goal` says where to go deep)
1. Practice > Cases. Try Mixed, Nominative, Accusative, Dative, Genitive and the
   levels All/A1/A2/B1/B2/C1. Fill the gap with der/die/das/den/dem/des.
   - Is exactly one answer right? Does the sentence sound natural?
   - After answering: is the explanation clear, the translation right, right and
     wrong marked correctly?
   - Before answering nothing may give the answer away: try Show hint and Chart.
   - Case colours: nominative blue, accusative amber, dative teal, genitive violet.
     A neutral colour before answering is intended.
2. Practice > der die das: choose the article for a noun.
3. Progress: statistics and mistakes.
4. Word bank: search "dog" and "der Hund", filter, tap a word for its card.
5. Grammar: cases, prepositions, noun endings.
6. Settings: language, light/dark, reset progress.
7. Arabic layout (the Word bank search list was just fixed), dark mode, small
   screens, large text, the Android back button.

No native speaker has reviewed the sentences yet: report every odd sentence or
translation, quoting it exactly.

Out of scope: audio, voices, vibration, anything that needs a real phone. With no
German voice the emulator speaks only the noun and shows a note: that is intended.

For every issue give: the screen, what happened, what you expected, and the
screenshot number(s).

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
