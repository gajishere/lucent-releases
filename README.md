<p align="center">
  <img src="assets/lucent-banner.jpg" alt="Lucent — Your papers. Your path to understanding. A glass book with a blue ribbon." width="100%">
</p>

<p align="center">
  <strong>A native desktop study workspace built around your actual exams.</strong><br>
  Turn past papers into connected study guides, spaced-repetition flashcards, timed mock exams, and passage-anchored AI tutoring.
</p>

<p align="center">
  <a href="https://github.com/gajishere/lucent-releases/releases/latest"><img src="assets/download-windows.svg" alt="Download Lucent for Windows" width="280" height="54"></a>
</p>

<p align="center">
  <strong>Lucent 2.0</strong> · Windows 10 / 11 (64-bit) · ~9.6 MB installer · No GitHub account needed<br>
  <sub>Native Rust + Tauri 2 desktop app. Local-first. Opens directly in its own window — zero Node.js required.</sub>
</p>

<p align="center">
  <a href="#inside-lucent-20">Tour</a> &nbsp; · &nbsp;
  <a href="#whats-new-in-20">What's new in 2.0</a> &nbsp; · &nbsp;
  <a href="#choose-your-ai-provider">AI providers</a> &nbsp; · &nbsp;
  <a href="#get-started">Get started</a> &nbsp; · &nbsp;
  <a href="#keep-lucent-up-to-date">Updates</a> &nbsp; · &nbsp;
  <a href="https://github.com/gajishere/lucent-releases/releases">Release notes</a>
</p>

---

## Inside Lucent 2.0

<p align="center">
  <img src="assets/shot-home-light.png" alt="Lucent 2.0 Home dashboard in Liquid Glass light theme showing the next study session, exam countdown, daily progress ring, floating glass dock, and native window controls." width="100%">
  <sub><strong>Home &amp; Almanac</strong> — Your next study block, exam countdown, and daily progress inside Lucent's Liquid Glass workspace.</sub>
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/shot-reader-light.png" alt="Lucent 2.0 Study Guide Reader showing key terms with LaTeX math, exam topic breakdown, contents sidebar, and passage-anchored Q&A." width="100%"><br>
      <strong>Connected Study Guides</strong><br>
      Read from key terms and exam weightings through guided chapters, formula sheets, and worked solutions. Highlight any sentence or equation to ask a question that stays anchored to that exact passage.
    </td>
    <td width="50%" valign="top">
      <img src="assets/shot-flashcards-dark.png" alt="Lucent 2.0 Almanac Flashcard Review in Midnight Aurora dark mode showing a math flashcard and Again, Hard, Good, Easy spaced-repetition rating bar." width="100%"><br>
      <strong>Almanac Flashcards · Midnight Aurora</strong><br>
      Key terms, formulas, and core concepts from every finished study guide sync automatically into your FSRS spaced-repetition deck with distraction-free focus review.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/shot-proctor-dark.png" alt="Lucent 2.0 Proctor mock exam results in Midnight Aurora dark mode showing total marks, strict mode status, per-question scores, and detailed feedback." width="100%"><br>
      <strong>Proctor Timed Mock Exams</strong><br>
      Generate exam-shaped mocks from your real past papers. Sit them on screen or on paper, upload handwritten pages from your phone, and get step-by-step feedback linked back to the teaching.
    </td>
    <td width="50%" valign="top">
      <img src="assets/shot-settings-light.png" alt="Lucent 2.0 Settings showing ChatGPT, Claude, and Google Antigravity connections alongside Gemini 4 model selection and connection testing." width="100%"><br>
      <strong>Three AI Providers, Full Control</strong><br>
      Connect ChatGPT, Claude Code, or Google Antigravity. Pick live models, build speeds (<code>Ultrafast</code> to <code>Accurate</code>), stage-by-stage Model Profiles, and Teaching Profiles.
    </td>
  </tr>
</table>

---

## What's new in 2.0

| Workspace & Performance | Study Loop |
| :--- | :--- |
| **Pure-Rust engine inside Tauri 2.** Rewritten from the ground up with an embedded Rust backend (`lucent-core`) and bundled SQLite — cutting the installer to **~9.6 MB** with zero Node.js runtime, instant reopen from the system tray, and frameless window controls. | **Study Guides from your real papers.** Upload past exams, lecture notes, syllabi, or answer keys (PDFs or photos). Review the extracted question inventory before building, then read offline or export a clean print/PDF copy. |
| **Liquid Glass &amp; Midnight Aurora.** Translucent glass surfaces across Home, Reader, Almanac, Proctor, and Settings with silky 60+ fps scrolling, smooth light/dark transitions, and a compact glass dock. | **Almanac daily study plans.** Set your exam dates and available hours; Lucent builds a day-by-day plan across courses, replans honestly when a day slips, syncs flashcards from guides, and exports to your calendar (`.ics`). |
| **English &amp; Bahasa Indonesia.** Switch the interface language anytime, and choose the teaching language independently for each study guide. | **Proctor &amp; Annex phone access.** Sit realistic timed mocks in Strict or Practice mode, and pair your phone privately over your own Tailscale tailnet (Annex) to review or photograph handwritten answers. |

---

## Choose your AI provider

Lucent works with the AI subscription you already have — never locking you into a single provider or creating a separate quota:

| Provider | How it connects | Capabilities |
| :--- | :--- | :--- |
| **ChatGPT** | Official browser OAuth sign-in | Text, images &amp; PDFs · Live model list · Reasoning effort |
| **Claude** | Paid Claude subscription via Claude Code CLI | Text, images &amp; PDFs · Opus / Sonnet / Haiku · Reasoning effort |
| **Google Antigravity** | Google Antigravity plan via `agy` CLI | Text, images &amp; PDFs (via ACP) · Live Gemini 4 models · Effort levels |

For every provider you can pick a **build speed** (`Ultrafast`, `Fast`, `Adaptive`, or `Accurate`) or create reusable **Model Profiles** to assign specific models to extraction, mapping, chapter writing, and worked solutions, plus **Teaching Profiles** to shape tone and depth.

---

## Get started

1. **Download and install.** Open the [latest release](https://github.com/gajishere/lucent-releases/releases/latest) and download **`Lucent_2.0.0_x64-setup.exe`** under **Assets**. Run the setup wizard.
2. **Connect your AI account.** Launch Lucent from the Start menu or desktop shortcut, open **Settings → AI account**, and connect **ChatGPT**, **Claude**, or **Google Antigravity**.
3. **Bring your papers.** Create a course, upload your past papers (PDFs or photos) and optional notes/syllabus, click **Analyse papers**, review the question inventory, and click **Build my study guide**.

> **Before you install:** Lucent supports Windows 10 and Windows 11 (64-bit). The installer is not yet Authenticode code-signed, so Windows SmartScreen may show an unknown-publisher prompt. Always download directly from this repository's Releases page (and verify against the `.sha256` checksum if desired).

> **Upgrading from Lucent 1.0 or earlier?** Right-click Lucent in the Windows system tray and choose **Exit / Quit Lucent**, then run **`Lucent_2.0.0_x64-setup.exe`** once. Your existing courses, guides, notes, flashcards, and schedules in `%LOCALAPPDATA%\Lucent` stay intact automatically — and all future `2.x` updates install seamlessly in-app.

---

## Keep Lucent up to date

Open **Settings → App updates**:

**Check for updates → Download update → Update and restart**

Lucent verifies every update against its pinned **minisign** cryptographic signature, waits until any active study-guide builds finish, writes an automatic pre-update SQLite backup (`before-update.db`), and restarts cleanly into the new version.

---

## Your workspace stays with you

Your papers, study guides, annotations, flashcards, mock exams, and schedules live locally on your computer in `%LOCALAPPDATA%\Lucent`. Saved guides, flashcards, and past mock results remain readable offline.

AI features require an internet connection and a connected account. Only the material needed for a request is sent to the provider you choose, using your own plan's allowance.

---

## Frequently asked questions

<details>
<summary><strong>Which release file should I download?</strong></summary>

Download **`Lucent_<version>_x64-setup.exe`** under **Assets**. The `.sig` and `latest.json` files are used by Lucent's signed in-app updater, and `.sha256` is the SHA-256 checksum for verification. GitHub's **Source code** archives are not the Windows installer.

</details>

<details>
<summary><strong>Where does Lucent save my study data?</strong></summary>

In `%LOCALAPPDATA%\Lucent` by default (never inside the program install folder). App updates preserve your data automatically, and you can take a one-click snapshot anytime from **Settings → Backup → Back up now**.

</details>

<details>
<summary><strong>What happens when I close the Lucent window?</strong></summary>

Closing the window keeps Lucent warm in the Windows system tray so reopening is instant (and Phone Access / Annex stays reachable when enabled). Click the tray icon to reopen, or right-click it and choose **Quit Lucent** to exit completely.

</details>

<details>
<summary><strong>Can I use Lucent offline or without an AI account?</strong></summary>

Yes — saved study guides, notes, flashcards, and completed mock results work offline. Analysing new papers, building guides, asking tutor questions, and marking new mocks require an internet connection and a connected ChatGPT, Claude, or Google Antigravity account.

</details>

<details>
<summary><strong>What if an AI explanation or mark looks wrong?</strong></summary>

AI can occasionally misread a symbol or drop a step. Review the extracted question inventory before building, cross-check important derivations against your answer key or original paper, and use **This mark looks wrong** in Proctor to flag any disputed step.

</details>

---

<p align="center">
  <strong>Start with the papers you have. Build the understanding you need.</strong><br><br>
  <a href="https://github.com/gajishere/lucent-releases/releases/latest">Download Lucent 2.0</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/gajishere/lucent-releases/releases">All releases</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/gajishere/lucent-releases/issues">Report a problem</a><br>
  <sub>Public Windows releases, documentation, and issue tracker for Lucent.</sub>
</p>
