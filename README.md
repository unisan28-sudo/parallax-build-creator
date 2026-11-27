# parallax-build-creator
A workshop-themed storytelling builder with separate Personality and Scenario exports for Janitor AI.
# ⚙️ Parallax Build Creator

### Grandius' Workshop — Where Stories Take Shape

Welcome to the Workshop! Parallax Build Creator is a browser-based storytelling toolkit designed for Janitor AI creators, RPG designers, and worldbuilders.

Rather than generating a predetermined storyline, Parallax allows users to assemble their own narrative framework by combining the content, genres, and storytelling approaches they want to experience.

Choose your materials, select your narrative tools, and assemble something uniquely your own.

---

## 🔧 Project Status

**Currently in development.**

The Parallax narrative framework has been designed. The interactive website, template-based generator, and export functionality are pending implementation and testing.

---

## 📖 What Is Parallax?

Parallax is a modular storytelling framework built around three complementary branches:

- **Content:** What exists within the experience.
- **Genres & Subgenres:** What kind of experience develops.
- **Storytelling Approaches & Add-ons:** How the experience develops and is presented.

These components can be combined to create distinctive narrative experiences while preserving creative freedom, character individuality, player agency, and meaningful continuity.

The framework emphasizes high-fidelity narration, immersion, and emergent storytelling rather than predetermined events and outcomes.

---

## 🛠️ How the Workshop Works

### 1. Content Selection

Choose the materials that will form the foundations of your experience.

Explore content across eight categories:

- Creatures & Entities
- Technology & Machinery
- Magic & Supernatural Phenomena
- Locations & Environments
- Objects & Artifacts
- Organizations & Civilizations
- Events & Activities
- Social & Relationship Content

### 2. Genre Selection

Select and combine genres and their associated subgenres to establish the narrative direction of your experience.

Each genre features an individual icon and a brief description explaining its narrative contribution.

### 3. Storytelling Selection

Choose the storytelling approaches and associated techniques that influence how your experience is developed and presented.

Each storytelling category features an individual icon and a brief explanation of its purpose.

### 4. Workbench Review

Review your current selections, make adjustments, and optionally introduce additional content before generating your finished build.

### 5. Generate

Assemble your selected components into a coherent narrative framework.

The generator produces:

- A unique build title composed from the selected content and genres.
- A brief paragraph introducing the resulting narrative premise.
- A separately generated Personality prompt.
- A separately generated Scenario prompt.

Both prompts are independently editable and copyable.

---

## 📐 Live Storyboard

The Workshop features a blueprint-inspired storyboard that updates as users assemble their narrative framework.

Selected content, genres, subgenres, storytelling approaches, and add-ons are displayed together, allowing users to visualize and adjust their developing build.

The storyboard represents the composition of the narrative framework rather than a predetermined sequence of story events.

---

## 🎛️ Advanced Workshop Controls

An optional collapsible settings panel provides additional control over generated outputs.

- Personality minimum token target
- Personality maximum token target
- Scenario minimum token target
- Scenario maximum token target

Token ranges are treated as generation targets. If the selected material cannot fit within the requested range without sacrificing its intended narrative contribution, the generator informs the user.

Token counts are estimates and may differ from those calculated by Janitor AI or the selected language model.

---

## 📋 Janitor AI Export Format

Parallax generates two independent, copy-and-paste-ready prompts corresponding to Janitor AI's separate character creation fields.

### Personality

Defines the character or narrator's role, selected storytelling approaches, genre influences, narrative techniques, interaction principles, and continuity.

### Scenario

Establishes the world premise, setting, selected narrative content, and relevant circumstances.

Both outputs follow a consistent authoring standard emphasizing:

- Clear prompt framing
- Natural-language prompt formulation
- Structured Markdown formatting
- Appropriate use of {{char}} and {{user}}
- Preservation of established narrative definitions
- Open-ended narrative development
- Player and character agency
- Minimal unnecessary repetition

Each output has its own dedicated copy button.

---

## 🧠 Design Philosophy

Parallax is built around the principle of providing a rich narrative framework without predetermining its creative output.

The selected components establish meaningful characteristics, relationships, influences, and possibilities. The language model determines their specific expression according to the established setting and unfolding experience.

The objective is not to tell the model exactly what story to write, but to provide the tools it needs to develop a coherent, immersive, and distinctive experience.

---

## 💻 Technical Foundation

Parallax Build Creator is designed as a lightweight, client-side web application.

- HTML
- CSS
- JavaScript
- Template-based generation
- GitHub Pages hosting
- No external AI API required
- No account required

The generator uses authored narrative definitions and composition templates rather than an external generative AI service.

---

## 🔬 Compatibility & Testing

Parallax Build Creator is designed specifically with Janitor AI character creation and LLM-based roleplay in mind.

The export conventions are informed by narrative design, prompt authoring practices, and LLM research. Compatibility and performance across JLLM and other language models will require practical testing.

Generated outputs remain editable so creators can further personalize their builds.

Parallax is an independent community project and is not officially affiliated with Janitor AI.

---

## ⚙️ About the Creator

**Created in the Workshop of @Grandius**

Dedicated to high-fidelity roleplay, immersive storytelling, innovative gameplay mechanics, and framework-driven character and world design.

*Build the framework. Discover the possibilities. Let the story emerge.*
