# Mindful: Interactive Wellness & Reflection Platform

Mindful is a comprehensive, client-side web application designed to support daily mental wellness through habit tracking, guided mindfulness exercises, and interactive emotional regulation tools. 

Built entirely with React, the platform emphasizes a minimalist, distraction-free aesthetic to reduce cognitive load while navigating the interface.

##  Features

### 1. Daily Maintenance Dashboard
* **Routine Tracking:** Morning and evening protocol checklists with a dynamic visual progress bar.
* **Quick Logging:** Rapid reflection inputs with mood categorization.
* **System Status:** Real-time check-in modal capturing the user's immediate emotional state upon entry.

### 2. Private Venting Room with NLP Analysis
A safe space for unstructured expression, utilizing native browser APIs for processing:
* **Voice to Text:** Real-time speech transcription using the Web Speech API.
* **Audio Archiving:** Local recording and playback of audio vents using the MediaStream API.
* **Pattern Recognition:** Client-side text analysis that scans journal entries for keywords, detects dominant emotions, and offers context-aware AI suggestions.

### 3. Cognitive Reset Games
A collection of custom-built, interactive exercises designed specifically without failure states to reduce stress and induce flow states:
* **Bubble Pop:** A fluid, physics-based canvas game with procedural generation and satisfying auditory feedback via the Web Audio API.
* **Sandfall:** A cellular automata particle sandbox (replicating falling sand mechanics) built natively on the HTML5 Canvas.
* **Color Crush:** A soothing, low-stakes pattern-matching puzzle with pastel aesthetics and gravity mechanics.

### 4. Acoustic & Meditation Environments
* **Procedural Meditation:** A guided breathing visualizer featuring customizable session lengths and an ultra-calm, paced Text-To-Speech (TTS) guide.
* **Soundscapes:** A dedicated environment for looping ambient acoustic tracks (Nature, Ocean, Rain, Zen).

### 5. Historical Archive
* **Calendar Heatmap:** A visual grid tracking the frequency and consistency of journal entries and mood check-ins.
* **Rich Entry Review:** Play back archived audio vents, read transcripts, and review the emotional NLP analysis from past dates.

##  Tech Stack

* **Frontend:** React.js (Hooks, Context API)
* **Styling:** Inline CSS with custom keyframe animations and Lucide-React icons.
* **Typography:** Google Fonts (IBM Plex Mono & IBM Plex Sans)
* **Native Browser APIs leveraged:**
  * `Web Speech API` (SpeechRecognition & SpeechSynthesis)
  * `MediaStream Recording API` (Microphone access & WebM audio blobs)
  * `Web Audio API` (Oscillator-based sound effect generation)
  * `HTML5 Canvas API` (Particle physics and rendering)

