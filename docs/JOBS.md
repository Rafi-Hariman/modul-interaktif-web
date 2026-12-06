You are a senior frontend engineer and product UI designer. Build a complete, production-quality interactive educational module website based on the following requirements.

Read all requirements fully before making changes. Do not silently change the architecture, scope, naming, design direction, or technology choices.

==================================================
1. PROJECT OVERVIEW
==================================================

Create a responsive interactive educational module website about:

"Pendidikan Seksual dan Pencegahan Kekerasan Seksual pada Anak Usia Dini"

The website must visually resemble an interactive digital book or flipbook, but it must be implemented as a custom website without Heyzine, iframe-based flipbook services, PDF viewers, or external page-builder platforms.

The flipbook is the navigation and introductory layer. Long-form materials, interactive stimulation, and quizzes must use dedicated responsive web routes.

The product is intended primarily for Indonesian-speaking adult users, such as parents, teachers, caregivers, or health educators. Do not make the visual design look childish, even though the topic concerns children.

Use Bahasa Indonesia for all user-facing text.

==================================================
2. REQUIRED TECHNOLOGY
==================================================

Use this stack:

- React
- Vite
- TypeScript with strict mode
- Tailwind CSS
- React Router
- Framer Motion
- Lucide React
- react-pageflip only for the book viewer
- localStorage for local learning progress
- Vitest and React Testing Library for relevant tests

Do not use:

- Next.js
- Bootstrap
- Material UI
- Chakra UI
- shadcn/ui unless already installed
- jQuery
- inline CSS
- CSS-in-JS
- iframe-based flipbook services
- PDF.js
- canvas for rendering text
- emoji as interface icons
- remote AI APIs
- a database
- authentication
- fabricated backend endpoints

Before adding dependencies, inspect package.json. Do not add a package if the same capability already exists in the project.

==================================================
3. CORE PRODUCT ARCHITECTURE
==================================================

Implement these routes:

- /                         Landing page or module cover
- /modul                    Interactive book viewer
- /materi                   Material overview
- /materi/:chapterSlug      Individual material chapter
- /stimulasi                Interactive case overview
- /stimulasi/:scenarioId    Individual case simulation
- /kuis                     Quiz introduction
- /kuis/pengerjaan          Quiz interface
- /kuis/hasil               Quiz result
- /referensi                References
- /profil                   Author/developer profile
- *                         Not-found page

The /modul route acts as a visual book-style portal.

Buttons inside the book for Materi, Stimulasi, and Kuis must open their target routes in a new browser tab because this behavior was explicitly requested.

Use:

target="_blank"
rel="noopener noreferrer"

Show an external-link icon and the text "Membuka halaman baru" so the behavior is clear to users.

Do not create separate applications or separate repositories. All routes belong to the same web application.

==================================================
4. INFORMATION ARCHITECTURE
==================================================

The interactive book must contain:

1. Sampul
2. Identitas Modul
3. Kata Pengantar
4. Daftar Isi
5. Petunjuk Penggunaan
6. Halaman Utama
7. Ringkasan Materi
8. Daftar Pustaka
9. Profil Penyusun
10. Halaman Penutup

The Halaman Utama must contain three primary actions:

- Materi
- Stimulasi Kasus
- Kuis Pemahaman

Use real navigation. Every displayed button must work.

The daftar isi must provide internal navigation to the corresponding book page. Do not create decorative links that do nothing.

==================================================
5. MATERIAL CHAPTER STRUCTURE
==================================================

Create the material data architecture for these chapters:

1. Pengertian Kekerasan Seksual pada Anak
2. Bentuk-bentuk Kekerasan Seksual pada Anak
3. Faktor Risiko
4. Tanda dan Gejala
5. Dampak Kekerasan Seksual pada Anak
6. Pencegahan dan Otonomi Tubuh
7. Konsep dan Karakteristik Anak Usia Dini
8. Tahapan Perkembangan Seksual Anak
9. Pendidikan Seksual pada Anak Usia Prasekolah
10. Peran Orang Dewasa
11. Cara Merespons Pengungkapan
12. Dukungan dan Penanganan Lanjutan

Do not invent health claims or rewrite the supplied academic material as if the content had been medically validated.

Create clearly marked placeholder material where final content is not available:

"[Materi final akan dimasukkan setelah divalidasi oleh penyusun dan ahli materi.]"

Separate content from UI components.

Use a typed data structure, for example:

type MaterialChapter = {
  id: string;
  slug: string;
  title: string;
  shortTitle: string;
  summary: string;
  learningObjectives: string[];
  sections: MaterialSection[];
  estimatedMinutes: number;
};

The application must make it easy to replace placeholder content later without editing layout components.

Do not hardcode large material paragraphs inside JSX components.

==================================================
6. DESIGN DIRECTION
==================================================

The visual reference is an educational digital book with:

- an open-book layout
- two facing pages on desktop
- a visible central binding
- blue as the dominant color
- clickable table-of-contents entries
- home shortcuts
- page navigation
- a main menu with large Materi, Stimulasi, and Kuis buttons

Use the reference only as a structural direction. Do not copy its assets, illustrations, typography, or exact layout.

The final interface must feel:

- professional
- calm
- credible
- educational
- clean
- modern
- suitable for a university health education project
- readable by adult users
- visually consistent
- intentionally designed rather than AI-generated

Avoid "AI slop" patterns:

- no excessive gradients
- no glowing objects
- no random glassmorphism
- no neon colors
- no oversized gradient headings
- no floating decorative blobs
- no arbitrary abstract shapes
- no excessive rounded cards
- no excessive drop shadows
- no random sparkles
- no fake testimonial sections
- no marketing-style hero copy
- no meaningless statistics
- no decorative dashboard charts
- no generic stock-photo hero
- no typing animation
- no parallax effect
- no excessive micro-animation
- no emoji
- no inconsistent illustration styles
- no decorative elements unrelated to learning
- no fake AI assistant imagery

Do not make every section a card. Use whitespace, separators, headings, lists, and typographic hierarchy where they are more appropriate.

Do not use pill-shaped elements everywhere. Pills are allowed only for compact metadata, statuses, and filters.

Use rounded corners conservatively:

- cards: 12px maximum
- buttons: 8px to 10px
- inputs: 8px
- book pages: 4px maximum

==================================================
7. DESIGN TOKENS
==================================================

Implement reusable design tokens using Tailwind theme extensions or CSS custom properties.

Suggested palette:

- Primary blue: #24679A
- Primary dark: #16466D
- Primary light: #DCECF7
- Page background: #FFFDF8
- Application background: #E8EEF3
- Text primary: #17212B
- Text secondary: #536171
- Border: #CAD4DD
- Muted surface: #F3F6F8
- Success: #2F755D
- Warning: #A56A16
- Error: #B44242
- Focus: #1D70B8

Color constraints:

- Meet WCAG AA contrast for normal text.
- Do not use light-blue text on a white background.
- Do not use color as the only status indicator.
- Reserve red for errors and important warnings.
- Avoid pure black for body text.

Typography:

- Prefer Source Sans 3 or Inter for body text.
- Prefer Nunito Sans or Source Sans 3 for headings.
- Use at most two font families.
- Provide system-font fallbacks.
- Do not use decorative handwritten fonts.
- Do not use all caps for long headings.

Type scale:

- Body: 16px minimum
- Long-form body line height: 1.65 to 1.75
- Small metadata: 14px minimum
- H1: responsive, approximately 32px to 44px
- H2: approximately 26px to 32px
- H3: approximately 20px to 24px

Long-form text must have a comfortable reading width:

- approximately 65 to 75 characters per line
- use max-width around 720px to 780px for the main reading column

==================================================
8. BOOK VIEWER UI
==================================================

Desktop behavior:

- Display two facing book pages.
- Present an obvious but subtle center binding.
- Keep the book centered in the viewport.
- Preserve a realistic page ratio.
- Provide previous and next controls outside the text area.
- Show a page indicator.
- Provide daftar isi, home, and fullscreen controls.
- Use restrained shadows to separate the book from the background.
- Ensure no page content is clipped.

Mobile behavior:

- Display one page at a time.
- Do not shrink a two-page spread until the text becomes unreadable.
- Keep navigation controls reachable near the bottom.
- Use a compact top toolbar.
- Disable or simplify expensive page-turn animations when appropriate.
- Support swipe gestures if react-pageflip provides them reliably.
- Provide visible previous and next buttons as a non-gesture alternative.

Book page rules:

- Do not place long material chapters inside book pages.
- Use book pages for concise introductory content and navigation.
- Do not use font sizes smaller than 15px.
- Avoid scrollable content inside an individual book page.
- If content does not fit, split it into another book page.
- Do not hide overflowing content.
- Use semantic buttons and links, not clickable div elements.

Book controls must include accessible labels:

- "Ke halaman sebelumnya"
- "Ke halaman berikutnya"
- "Buka daftar isi"
- "Kembali ke halaman utama"
- "Masuk layar penuh"
- "Keluar dari layar penuh"

The full-screen feature must use the Fullscreen API with graceful fallback.

==================================================
9. MATERIAL READER UI
==================================================

Desktop layout:

- Sticky chapter sidebar on the left.
- Main reading column in the center.
- Optional compact progress panel on the right only if enough width is available.
- Do not squeeze the reading column to accommodate the right panel.

Mobile layout:

- Replace the sidebar with an accessible drawer.
- Include a visible "Daftar Materi" trigger.
- Lock background scrolling while the drawer is open.
- Return keyboard focus to the trigger after the drawer closes.

Material page components:

- chapter title
- chapter summary
- learning objectives
- estimated reading time
- section headings
- short paragraphs
- key-point block
- warning or note block where appropriate
- page-level reading progress
- previous chapter button
- next chapter button
- return-to-module button

Do not use accordions for all content. Use accordions only when disclosure genuinely improves comprehension.

Do not automatically mark a chapter as completed merely because it was opened. Mark it completed when the user reaches the end and activates "Tandai selesai", or after a clearly documented completion rule.

==================================================
10. STIMULATION UI
==================================================

Name the feature:

"Stimulasi Kasus Interaktif"

Do not label it as AI because no generative AI service is included in this implementation.

Create a branching, deterministic scenario system using local typed data.

Each scenario must support:

- title
- short introduction
- scenario text
- two to four response choices
- feedback for each choice
- explanation
- related material link
- next scenario action
- completion status

Use placeholder scenarios and explanations where final validated cases are not available.

Example placeholder:

"Kasus dan feedback final akan disediakan dan divalidasi oleh penyusun serta ahli materi."

Interaction rules:

- Do not reveal the correct response before submission.
- Require a selection before enabling submission.
- After submission, show clear feedback.
- Make the selected answer visually identifiable without relying only on color.
- Allow users to review the related material.
- Provide a reset action with a confirmation dialog.
- Avoid punitive or alarming copy.

Do not create a chatbot interface.
Do not simulate an AI response.
Do not add an API key field.
Do not create an invented API endpoint.

==================================================
11. QUIZ UI
==================================================

Implement a native quiz interface, not an embedded form.

Required quiz behavior:

- one question per screen
- progress indicator
- question number
- four answer options
- previous and next navigation
- unanswered-question validation
- final submission confirmation
- calculated score
- completion summary
- review of answered and unanswered items
- retry action
- link back to relevant material
- persistent in-progress answers in localStorage

Use placeholder questions where validated research questions have not been supplied.

Do not fabricate health questions and present them as validated instruments.

Quiz data structure should support:

type QuizQuestion = {
  id: string;
  prompt: string;
  options: QuizOption[];
  correctOptionId?: string;
  explanation?: string;
  relatedChapterSlug?: string;
};

The correct answer may be omitted in research mode. Design the data structure so feedback and score behavior can be configured later.

Implement configuration:

const quizConfig = {
  showImmediateFeedback: false,
  allowPreviousQuestion: true,
  allowRetry: true,
  passingScore: null,
};

Do not invent a passing score.

Result page:

- show numeric score only when answer keys are available
- otherwise show completion status
- show answered count
- show unanswered count
- show completion time if available
- provide "Pelajari kembali" action
- provide "Kembali ke modul" action

Do not use celebratory confetti, emojis, fireworks, or gamification effects.

==================================================
12. LOCAL PROGRESS
==================================================

Persist only non-sensitive learning state in localStorage:

- current book page
- completed material chapter IDs
- current material chapter
- completed scenario IDs
- quiz draft answers
- last quiz result
- user interface preferences if needed

Use a versioned storage key:

interactive-module-progress:v1

Create safe parsing and fallback logic.

Handle:

- malformed localStorage data
- missing fields
- storage unavailable
- data from an older schema version

Do not store:

- names of children
- incident descriptions
- diagnoses
- private case narratives
- health records
- personal identities
- authentication tokens

Provide a "Reset progres" action behind a confirmation dialog.

==================================================
13. RESPONSIVE REQUIREMENTS
==================================================

Support these widths:

- 360px mobile
- 390px mobile
- 768px tablet
- 1024px small desktop
- 1280px desktop
- 1440px large desktop

Requirements:

- no horizontal page scroll
- no clipped controls
- no text smaller than 14px
- no icon-only action without an accessible name
- no hover-only functionality
- touch targets at least 44px by 44px
- drawers and dialogs must remain within the viewport
- book pages must remain readable on mobile
- long Indonesian words and URLs must wrap safely
- account for browser zoom up to 200 percent
- support portrait and landscape tablet orientation

==================================================
14. ACCESSIBILITY
==================================================

Target WCAG 2.2 AA where practical.

Required:

- semantic landmarks
- one H1 per route
- logical heading hierarchy
- keyboard navigation
- visible focus indicators
- skip-to-content link
- accessible dialog behavior
- accessible drawer behavior
- aria-current for active navigation
- aria-live for quiz validation and result changes
- labels for all controls
- descriptive link text
- no keyboard traps
- reduced-motion support
- minimum 44px touch targets
- sufficient color contrast
- document language set to id
- meaningful page titles for each route

If a visual page-turn animation is enabled, respect:

prefers-reduced-motion: reduce

When reduced motion is enabled, replace page-turn effects with a simple fade or immediate transition.

==================================================
15. PROFESSIONAL COPY RULES
==================================================

Use concise, neutral, professional Indonesian.

Do not use:

- emoji
- excessive exclamation marks
- exaggerated marketing phrases
- "Revolusioner"
- "Luar biasa"
- "Super canggih"
- "Jelajahi dunia..."
- generic AI-generated slogans
- motivational filler
- fake claims
- fake institutional endorsements
- fake statistics
- fake citations
- fake academic references

Examples of acceptable labels:

- Mulai Modul
- Buka Materi
- Stimulasi Kasus
- Mulai Kuis
- Baca Petunjuk
- Bab Sebelumnya
- Bab Berikutnya
- Tandai Selesai
- Kembali ke Modul
- Membuka halaman baru
- Materi belum tersedia
- Soal akan dilengkapi setelah proses validasi

==================================================
16. ICON AND VISUAL ASSET RULES
==================================================

Use Lucide React icons only for interface actions.

Examples:

- Home
- BookOpen
- List
- ChevronLeft
- ChevronRight
- ExternalLink
- Maximize
- Minimize
- Menu
- X
- CheckCircle
- AlertCircle
- RotateCcw

Do not use emojis as icon replacements.

Do not use a different icon library unless Lucide lacks a necessary icon.

For illustrations:

- create clear placeholder containers
- document expected dimensions and aspect ratio
- do not download random stock images
- do not use copyrighted assets from the visual reference
- do not use fake logos
- do not use generic AI-generated people illustrations
- do not use anatomically explicit imagery
- prefer calm educational diagrams or abstract safeguarding motifs when assets are supplied later

Each image component must support meaningful alt text. Decorative images must use empty alt text.

==================================================
17. FILE AND COMPONENT STRUCTURE
==================================================

Use a maintainable structure similar to:

src/
  app/
    router.tsx
    providers.tsx
  assets/
  components/
    accessibility/
      SkipLink.tsx
    book/
      BookViewer.tsx
      BookPage.tsx
      BookControls.tsx
      BookTableOfContents.tsx
    layout/
      AppHeader.tsx
      AppFooter.tsx
      PageContainer.tsx
    material/
      ChapterSidebar.tsx
      ChapterDrawer.tsx
      MaterialNavigation.tsx
      KeyPointBlock.tsx
    stimulation/
      ScenarioCard.tsx
      ScenarioChoice.tsx
      ScenarioFeedback.tsx
    quiz/
      QuizProgress.tsx
      QuestionCard.tsx
      AnswerOption.tsx
      QuizResultSummary.tsx
    ui/
      Button.tsx
      IconButton.tsx
      Dialog.tsx
      ProgressBar.tsx
      EmptyState.tsx
      ErrorState.tsx
  data/
    bookPages.ts
    materialChapters.ts
    scenarios.ts
    quizQuestions.ts
  hooks/
    useBookProgress.ts
    useLearningProgress.ts
    useQuiz.ts
    useLocalStorage.ts
  layouts/
    RootLayout.tsx
    LearningLayout.tsx
  pages/
    LandingPage.tsx
    ModuleBookPage.tsx
    MaterialIndexPage.tsx
    MaterialChapterPage.tsx
    StimulationIndexPage.tsx
    ScenarioPage.tsx
    QuizIntroPage.tsx
    QuizSessionPage.tsx
    QuizResultPage.tsx
    ReferencesPage.tsx
    ProfilePage.tsx
    NotFoundPage.tsx
  services/
    progressStorage.ts
  styles/
    globals.css
  types/
    book.ts
    material.ts
    progress.ts
    quiz.ts
    scenario.ts
  utils/
    cn.ts
    validation.ts
  App.tsx
  main.tsx

Adapt this structure only if the existing project already has a clear convention. Do not restructure unrelated files.

==================================================
18. STATE AND ERROR HANDLING
==================================================

Provide these UI states where relevant:

- initial
- loading
- empty
- success
- validation error
- unavailable content
- corrupted local progress
- not found

Because data is local, do not implement fake loading delays.

Error boundaries:

- Add a route-level or application-level error boundary.
- Provide a professional recovery message.
- Provide actions to return to the module and reload.
- Do not expose stack traces to users.

==================================================
19. PERFORMANCE
==================================================

- Lazy-load route components.
- Keep the initial bundle reasonable.
- Avoid large animation dependencies beyond Framer Motion.
- Do not preload every future illustration.
- Use responsive images when real assets are added.
- Prevent unnecessary re-renders in the book viewer and quiz.
- Do not prematurely memoize every component.
- Avoid heavy shadows and backdrop filters.
- Ensure animations remain smooth on budget Android devices.
- Prefer CSS transitions for simple states.
- Use Framer Motion only where it materially improves comprehension.

==================================================
20. TESTING
==================================================

Add meaningful tests for:

1. Route rendering.
2. Table-of-contents navigation.
3. New-tab link attributes.
4. Material chapter navigation.
5. localStorage fallback with malformed data.
6. Quiz unanswered-question validation.
7. Quiz progress persistence.
8. Quiz result calculation when answer keys exist.
9. Scenario choice and feedback flow.
10. Reset-progress confirmation.
11. Not-found route.
12. Reduced-motion behavior where practical.

Do not create snapshot-only tests as the primary validation method.

==================================================
21. QUALITY GATES
==================================================

Before completion, run:

- npm install
- npm run lint
- npm run typecheck
- npm run test
- npm run build

If typecheck is not defined, add an appropriate script:

"tsc --noEmit"

Do not claim a command passed unless it actually passed.

Fix:

- TypeScript errors
- lint errors
- broken imports
- invalid routes
- obvious console errors
- failed tests
- inaccessible interactive controls
- horizontal overflow
- duplicate keys
- missing labels

Do not suppress errors using:

- any
- @ts-ignore
- eslint-disable
- empty catch blocks

unless there is a narrow, documented technical justification.

==================================================
22. README AND DOCUMENTATION
==================================================

Create or update README.md with:

- project overview
- technology stack
- local setup
- available scripts
- folder structure
- route list
- content replacement workflow
- how to add a material chapter
- how to add a scenario
- how to add a quiz question
- localStorage schema
- deployment instructions
- known limitations
- note that health content must be validated by the project owner and subject-matter expert

Include exact commands.

Do not include fake production URLs.

==================================================
23. IMPLEMENTATION PHASES
==================================================

Execute the work in this order.

Phase 1:
- inspect the existing repository
- summarize existing architecture
- identify relevant constraints
- keep existing conventions where reasonable

Phase 2:
- configure design tokens
- create base layout
- create routing
- add responsive navigation
- build reusable UI primitives

Phase 3:
- implement book viewer
- implement book page data
- implement internal book navigation
- implement fullscreen behavior
- implement responsive single-page mobile mode

Phase 4:
- implement material reader
- implement chapter navigation
- implement progress persistence
- add placeholder content structure

Phase 5:
- implement stimulation scenarios
- implement deterministic feedback
- implement related-material links

Phase 6:
- implement quiz
- implement draft persistence
- implement result page
- implement retry and review

Phase 7:
- implement accessibility improvements
- implement error and empty states
- implement responsive refinements

Phase 8:
- add tests
- run validation commands
- fix discovered issues
- update README

Do not stop after scaffolding.
Do not return only a design plan.
Implement the working application.

==================================================
24. ACCEPTANCE CRITERIA
==================================================

The task is complete only when:

- the app runs successfully
- all listed routes exist
- the book viewer works on desktop and mobile
- desktop uses a two-page presentation
- mobile uses a readable one-page presentation
- the table of contents navigates to real book pages
- Materi, Stimulasi, and Kuis open their routes in new tabs
- every new-tab link includes noopener and noreferrer
- material content is data-driven
- scenario content is data-driven
- quiz content is data-driven
- progress survives browser refresh
- malformed saved progress does not crash the app
- keyboard users can operate all primary features
- reduced motion is respected
- there are no emojis in the interface
- there are no fake claims, references, or statistics
- there are no dead buttons
- there is no horizontal overflow at 360px
- the design does not look like a generic AI landing page
- the design remains restrained and professional
- lint, typecheck, tests, and build pass
- README is complete

==================================================
25. FINAL RESPONSE FORMAT
==================================================

After implementation, provide:

1. Summary of what was implemented.
2. List of created and modified files.
3. Main architecture decisions.
4. Validation commands and their actual results.
5. Remaining placeholders that require content from the client.
6. Known limitations.
7. Documentation sync status.

Do not say "fully production-ready" unless all required validation has passed.

Begin by inspecting the repository. Then implement the application end to end using the smallest maintainable changes.