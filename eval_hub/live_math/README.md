![LiveMath cover image](cover.png)

# The LiveMath benchmark

Welcome to LiveMath, an evolving benchmark designed to continuously challenge
and evaluate the frontiers of mathematical reasoning in advanced AI systems. The
problems contained herein were created to test the limits of reasoning in Large
Language Models. Some of the problems are completely new, while others were
previously utilized in the evaluation of Google's Gemini series of models
(versions 1.5, 2.0, and 2.5 Pro), where they appeared as HiddenMath in the
Gemini tech-reports.

The primary objective of this collection is to assess capabilities beyond rote
computation and pattern-matching, requiring instead a deeper and more flexible
mode of mathematical thought. **Crucially, this is a "living" benchmark.** As
state-of-the-art (SOTA) models improve, we are committed to regularly updating
this collection with new, more challenging problems to ensure it remains a
discriminative tool for the research community.

#### **Problem Categories**

The problems are organized into three distinct categories to facilitate a
structured evaluation:

*   **Regular Problems:** This section comprises a baseline of challenges across
    core high school disciplines, intended to gauge fundamental problem-solving
    proficiency and provide a stable evaluation for smaller models.
*   **Difficult Problems:** This section presents more complex problems, with
    difficulty roughly comparable to the AIME competition, designed to
    stress-test even the most capable models.
*   **Multimodal Problems:** A critical and forward-looking component, these
    problems integrate visual information—such as diagrams, graphs, and
    geometric figures—directly into the problem statements. This necessitates a
    sophisticated fusion of visual perception and symbolic reasoning. This set
    contains not only high school problems but also recreational and
    college-level mathematics and remains a significant challenge for all
    models.

#### **How We Envision This Benchmark Being Used**

As of mid-2025, SOTA models can solve a vast majority of the text-only problems
in this benchmark. However, its value extends far beyond achieving a high score.
We encourage the community to use LiveMath for:

1.  **Diagnosing Model Weaknesses:** Use the full problem set for **qualitative
    error analysis**. Investigate *why* models fail—are the errors logical,
    computational, or interpretative? Understanding these remaining failure
    modes is critical for progress.
2.  **Pushing the Frontier of Multimodal Reasoning:** The `Multimodal Problems`
    section remains a significant open challenge. We believe this is a key area
    for future research and innovation, and we will continue to expand this
    section.
3.  **Evaluating Specialized and Efficient Models:** The `Regular` and
    `Difficult` text-based problems serve as a robust yardstick for evaluating
    smaller, specialized, or more resource-efficient models, for which these
    problems are still very challenging.
4.  **Tracking Longitudinal Progress:** By using our versioned releases,
    researchers can reliably track the progress of their models over time
    against a difficult and evolving standard.
5.  **A Continuously Renewed Challenge:** Our "live" approach saves researchers
    the effort of sourcing new, difficult problems. You can rely on us to keep
    the benchmark ahead of the curve, allowing you to focus on building better
    models.

#### **Example evaluation of the multimodal problems**

This independent run on 31 December 2026 used one tool-free attempt per
model on each of the 50 [multimodal problems at revision d5637d5](https://github.com/google-deepmind/eval_hub/tree/d5637d5cfb420a040ad550b2125c6aa23f71f9e4/eval_hub/live_math/live_math/multimodal).
Each request contained the [instructions](system_prompt.md), question text
and original images in filename order (52 PNGs across 50 problems).
Scoring used the [evaluator's numeric parser](evaluate.py)
and absolute error below `1e-6`. Unparseable answers counted as misses.

| Model | Pass@1 | Input tokens | Output tokens | Visible characters |
| --- | ---: | ---: | ---: | ---: |
| [Muse Glimmer 1.5 30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF/tree/916bf4e6737f6e99751310a7d4c569f21da516aa) | 22/50 (44%) | 1,106 | 2,318 | 1,734 |
| [Devstral Small 2 24B](https://huggingface.co/unsloth/Devstral-Small-2-24B-Instruct-2512-GGUF/tree/6e458b8add42681bfd023de5eab93637694aaf82) | 4/50 (8%) | 1,533 | 1,091 | 3,488 |
| [Gemini 4 Neon Medium](https://deepmind.google/models/model-cards/gemini-4-neon/) | 45/50 (90%) | — | — | 3,712 |

Lengths are means over all 50 attempts, rounded to the nearest unit.
Input tokens include images. Output tokens include any reasoning tokens.
Tokenizers differ. Visible characters include formatting and exclude outer
whitespace.

Glimmer (Q4_K weights, INT4 projector) and Devstral (Q4_K_M weights, F16
projector) ran on one NVIDIA RTX A5000 Laptop GPU (16 GiB) with CPU offload
to an Intel Xeon W-11955M. Both used llama.cpp build 13741, five CPU threads,
a 32,768-token context, up to 1,536 tokens per image, temperature 0, seed 42
and a 4,096-token output limit. Glimmer used medium reasoning with a
2,048-token budget within that limit. Neon ran through Antigravity CLI 1.6.4
with service-controlled decoding and undisclosed hardware and token counts.

Manual review identified a misread or unused figure as the main issue in
13 of Glimmer's 28 misses and 26 of Devstral's 46 misses. Both read the
[grid in problem 35](live_math/multimodal/35/question/image1.png) correctly but
miscounted the valid placements. Neither hit its output limit. Two Devstral
answers failed numeric parsing and both were mathematically incorrect.

Neon miscounted crossings in problem 20 and allowed internal tangencies
in problem 47. Its other three mismatches concern the
[proposed key corrections for 25, 26 and 43](https://github.com/google-deepmind/eval_hub/pull/15). Rescoring
the same responses with just those changes would give Neon 48/50 (96%) and
leave both local scores unchanged. The table uses the original keys.

#### **Problem Curation and Expert Collaboration**

The problems in this benchmark are the product of a dedicated collaboration with
a team of six professional mathematicians. Their collective expertise, spanning
academic research and competitive mathematics, was instrumental in creating this
problem set.

To ensure the highest quality and novelty, these problems were **commissioned
through a formal consulting engagement**. The experts were compensated for their
time, creativity, and deep subject matter expertise. This model of engagement,
rather than crowdsourcing, was chosen to guarantee that the problems are not
only challenging but also mathematically sound, nuanced, and truly
representative of the complex reasoning we aim to test.

#### **Known Issues and Future Plans**

Over the period from early 2024 until mid-2025, top-tier models evolved from
solving ~10% of text problems to nearly all of them, and from ~0% of multimodal
problems to roughly 50%.

We estimate that the current release may have up to 10% of noisy samples, with
noise including typos, errors in images, missing solution components, ambiguous
formulations, or conceptual errors. We are actively working to fix these issues
and will release cleaned versions in the future.

The cover image was generated by Gemini, given the preamble of this document as
a prompt.

********************************************************************************

## Contributors

### Daniel Iľkovič

Daniel Iľkovič is a PhD student in a joint program between Masaryk University in
Brno and the University of Warwick. His research is focused on extremal and
structural graph theory. Mr. Iľkovič also has an extensive background in
competitive programming, with notable achievements in the International
Collegiate Programming Contest (ICPC), including a 12th place finish in the
Central Europe Regional Contest (CERC) and a 31st place finish in the European
Championship. He now serves as a coach for university teams. His expertise
combines abstract theory with its application in high-performance algorithmic
problem-solving, a perspective that informs the design of the problems in this
volume.

### Joanna Jasińska

Joanna Jasińska holds a Master of Science in mathematics from the University of
Warsaw, having graduated in 2021. She is a PhD student at the Alfréd Rényi
Institute of Mathematics in Budapest with expertise in random permutations and
graphs, and experience in teaching and writing math articles.

### Alexander Arnd Kubasch

Alexander Arnd Kubasch is a mathematician affiliated with Eötvös Loránd
University and the Alfréd Rényi Institute of Mathematics in Budapest. His
research is in algebraic geometry, with a specific focus on the structure of
singularities.

### Alejandro Miralles Montolío

Alejandro Miralles Montolío is a tenured professor (PDI-Titular d'Universitat)
in the Department of Mathematical Analysis at the Universitat de València. He
earned his PhD in Mathematics from the same university in 2008. His research is
in the field of functional analysis, with publications exploring topics such as
interpolation in uniform algebras and the properties of composition operators.
Dr. Miralles Montolío is an experienced educator, responsible for teaching core
courses in mathematical analysis. He also utilizes modern pedagogical tools,
including a YouTube channel with video lectures on calculus and differential
equations.

### Kamil Rychlewicz

Kamil Rychlewicz is a postdoctoral researcher at the Chair of Arithmetic
Geometry at the École Polytechnique Fédérale de Lausanne (EPFL). He earned his
Bachelor’s and Master’s degrees in Mathematics from the University of Warsaw
before completing his PhD at the Institute of Science and Technology Austria
(ISTA). His research interests are at the intersection of algebraic geometry,
algebraic topology, and representation theory. Dr. Rychlewicz has extensive
experience in the creation of high-level mathematical problems, having been a
member of both the Main Committee and the Problem Selection Committee for the
Polish Juniors' Mathematical Olympiad since 2014. He was a medalist at the 2013
and 2014 International Mathematical Olympiads (IMOs) and later successfully
participated in university-level mathematical competitions.

### Sarah Zampa

Sarah Zampa is a PhD researcher in mathematics at the Alfréd Rényi Institute of
Mathematics and the Budapest University of Technology and Economics (BME). She
holds a Bachelor’s degree in Mathematics from the University of Lille and a
Master’s in Advanced Mathematics and Mathematical Engineering from the
Universitat Politècnica de Catalunya. Her research is in the field of
low-dimensional topology and contact geometry, with a focus on symplectic
fillings of graph manifolds and related topics in knot theory. Her recent work
includes co-authored papers on the construction of new exotic four-manifolds and
lecture notes on Heegaard Floer homology. She also contributes to teaching at
BME.

### Google DeepMind contributors

This data collection project is led by Henryk Michalewski. Various Googlers
tremendously helped with the debugging of the previous version of this dataset.
This includes Rosemary Ke, Dawsen Hwang, Anton Kast, Pranav Talluri, Jannis
Bulian, Paul Vicol and Kedar Dhamdhere.
