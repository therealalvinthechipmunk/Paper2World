# Paper2World

### Understanding complex research papers in a go.

Paper2World transforms dense research papers into clear, narrated,
animated explanations. Upload a paper, choose an explanation level, and
get a structured explainer that combines conceptual teaching,
mathematical animation, and synchronized narration.

<p align="center">
  <img src="flow_matching.gif" alt="Flow Matching animated explanation" width="100%">
</p>

<p align="center">
  **From Research Paper to Animated Explanation**<br>
  An animated explanation of
  [**Flow Matching for Generative Modeling**]([https://www.google.com/goto?url=CAESWAHEIkXX6SVSCInjUr022IJ7IbbO-VH_l0JQgOIpwztxIz2BLA7_8ToJhFJ9Mrim8ySLG9Avvk6i8iu9XmxUHCSisU1_iMFzKBnglqDseBzs32NRH_tIOl4](https://arxiv.org/abs/2210.02747))<br>
  *The foundation behind diffusion models.*
</p>

## How it works

Paper2World turns a research paper into an explainer through a
multi-stage pipeline:

1.  **Explanation generation** --- An LLM reads the paper and creates a
    structured lesson plan, breaking complex ideas into teachable
    segments.
2.  **Explanation judging** --- A separate evaluator checks the
    educational quality and requests revisions when the explanation
    needs improvement.
3.  **Parallel generation**
    -   **Animation code:** an LLM generates Python scenes for Manim,
        using Manim documentation retrieval (RAG) to ground code
        generation and help recover from API or execution errors.
    -   **Narration:** text-to-speech generates the spoken explanation
        in smaller beats, with timing metadata derived from the audio.
4.  **Manim rendering** --- The generated Python scenes are executed to
    produce animated video segments.
5.  **Audio-video synchronization** --- FFmpeg aligns the rendered
    animation with the narration and merges them into synchronized
    segments.
6.  **Final video** --- Completed segments are assembled into a narrated
    explainer video.

## Architecture

The high-level flow is:

``` mermaid
flowchart TD
    A["Research paper PDF"] --> B["Explanation generator"]
    B --> C["Structured lesson plan"]
    C --> D["Explanation judge"]
    D -->|Revise| B
    D -->|Approved| E["Parallel generation"]

    E --> F["Manim code generation"]
    E --> G["Audio generation and beat timing"]

    F --> H["Execute and validate"]
    H -->|Error| I["Manim documentation RAG"]
    I --> F
    H -->|Success| J["Manim rendering"]

    G --> K["Audio timeline"]
    J --> L["Audio-video synchronization"]
    K --> L
    L --> M["Synchronized segments"]
    M --> N["Final explainer video"]
```

## Key engineering ideas

-   **Specialized LLM stages:** explanation, evaluation, and
    animation-code generation have distinct responsibilities.
-   **LLM-as-judge feedback:** generated explanations can be reviewed
    and revised before production.
-   **Documentation-grounded code generation:** Manim documentation can
    be retrieved to help correct generated code when execution fails.
-   **Execution-based feedback:** generated scenes are run, and errors
    can be fed back into the code-generation process.
-   **Beat-level narration timing:** measured TTS audio durations
    provide timing information for animation synchronization.
-   **Pipeline processing:** independent segments can move through
    generation, rendering, and synchronization without waiting for the
    entire video to be produced.
-   **Resumability:** checkpoints and reusable outputs can reduce
    repeated work after an interrupted run.
