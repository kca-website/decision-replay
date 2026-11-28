# Εσύ τι θα έκανες; / What Would You Do?

## English overview

**What Would You Do? / Decision Replay** is a bilingual educational simulator for ages 10–15. Learners explore digital and social dilemmas, choose a response, see a possible consequence, reflect and replay the same situation with another choice.

- 18 individual scenarios about the internet, AI and friendships.
- 12 teacher-led classroom activities, designed for a shared screen and aggregate voting.
- Greek and English, with simple-language support and printable worksheets.
- No student account, individual score or open-ended AI chat in the core experience.
- React 18, TypeScript, Vite, Tailwind CSS and i18next.

The scenarios use authored content rather than live model generation. This is an AI-assisted software development project about AI literacy, not an LLM-powered simulator.

**Local setup:** Node.js 18+, `npm install`, then `npm run dev`. Suggested checks: `npx tsc --noEmit` and `npm run build`.

**Creator:** Konstantinos Koustas. MIT license; see the repository license.

## Ελληνική τεκμηρίωση

Σύντομος, δίγλωσσος simulator πραγματικών ψηφιακών και κοινωνικών διλημμάτων για ηλικίες **10–15**.

Ο μαθητής μπαίνει σε μια μικρή κατάσταση από την καθημερινότητα, επιλέγει τι θα έκανε, βλέπει μια πιθανή συνέπεια και μπορεί να κάνει **Replay** της ίδιας στιγμής με άλλη επιλογή. Δεν υπάρχει σκορ ή ατομική βαθμολόγηση.

## Τι περιλαμβάνει

- 18 σύντομα student scenarios για **Internet, AI και Φίλους**.
- Δύο καθαρές ηλικιακές ζώνες: **10–12** και **13–15**, με 9 ιστορίες η καθεμία.\n- Σε κάθε ηλικιακή ζώνη: 3 Internet + 3 AI + 3 Φίλοι.\n- Replay της ίδιας κατάστασης ώστε να συγκρίνονται διαφορετικές συνέπειες.
- Προετοιμασμένες ερωτήσεις αναστοχασμού, χωρίς ελεύθερο AI chat.
- **Teacher Sessions** για μία οθόνη / διαδραστικό πίνακα.
- 12 έτοιμες δραστηριότητες τάξης με δύο γύρους ψηφοφορίας.
- Debrief ανάλογα με το αν η τάξη συγκλίνει, διχάζεται ή έχει ουσιαστική μειοψηφία.
- Απλή γλώσσα / ΕΑΕ.
- Εκτυπώσιμο worksheet.
- Ελληνικά και αγγλικά.
- Χωρίς λογαριασμό μαθητή και χωρίς ονόματα μαθητών.

## Βασικές διαδρομές

```text
/                    αρχική
/scenarios           βιβλιοθήκη student scenarios
/scenario/:id        ατομικό scenario + συνέπεια + replay
/teacher             projector-first Teacher Sessions
/privacy             πολιτική απορρήτου της τρέχουσας εμπειρίας
```

## Αρχή ιδιωτικότητας

Η βασική εμπειρία σχεδιάζεται με data minimisation:

- δεν απαιτείται login,
- δεν ζητούνται όνομα, email ή προσωπική ιστορία,
- οι ερωτήσεις αναστοχασμού είναι στατικό/επιμελημένο περιεχόμενο,
- στη λειτουργία τάξης καταχωρίζονται μόνο συνολικές ψήφοι ή ομάδες,
- δεν χρειάζονται κινητά μαθητών.

## Τεχνολογία

- React 18
- TypeScript
- Vite
- Tailwind CSS
- react-i18next
- react-router-dom
- Lucide React

## Τοπική εκτέλεση

Απαιτείται Node.js 18 ή νεότερο.

```bash
npm install
npm run dev
```

### Έλεγχοι πριν από deploy

```bash
npx tsc --noEmit
npm run build
```

## Deploy

Το project είναι Vite SPA και το `vercel.json` χειρίζεται το rewrite των client-side routes.

## Κατεύθυνση προϊόντος

Δεν επιχειρεί να είναι LMS ή γενικό εκπαιδευτικό portal. Ο πυρήνας είναι:

```text
ρεαλιστική στιγμή
→ επιλογή
→ πιθανή συνέπεια
→ σύντομος αναστοχασμός
→ replay με διαφορετική επιλογή
```

Στην τάξη ο ίδιος πυρήνας γίνεται συλλογική συζήτηση από μία οθόνη, χωρίς ατομικά δεδομένα μαθητών.

## License

MIT — δες το `LICENSE`.

## Made by

Konstantinos Koustas
