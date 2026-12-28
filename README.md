# Paper2World

### Understanding complex research papers in a go.

Paper2World transforms dense research papers into clear, narrated,
animated explanations. Upload a paper, choose an explanation level, and
get a structured explainer that combines conceptual teaching,
mathematical animation, and synchronized narration.

```{=html}
<p align="center">
```
`<img src="assets/paper2world-architecture.png" alt="Paper2World system architecture: research paper PDF through explanation generation, judging, code and audio generation, Manim rendering, synchronization, and final explainer video" width="100%">`{=html}
```{=html}
</p>
```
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

## Technology

  Area                     Technologies
  ------------------------ ------------------------------------------
  Frontend                 React
  Backend                  Python, FastAPI
  LLM integration          OpenRouter and supported model providers
  Retrieval                Embeddings, ChromaDB
  Animation                Manim
  Narration                Text-to-speech providers
  Media processing         FFmpeg, ffprobe
  Progress updates         Server-Sent Events (SSE)
  Validation and schemas   Python, Pydantic
  Concurrency              Python thread-based execution

## Repository layout

The repository is organized around the research-to-video pipeline. The
main areas include:

-   `src/research_viz/` --- research visualization and generation
    pipeline.
-   `src/research_viz/manim_generator/` --- explanation generation,
    Manim code generation, and scene validation.
-   `src/research_viz/audio_generator/` --- narration and beat-level
    audio generation.
-   `src/research_viz/providers/` --- model-provider integrations.
-   `src/research_viz/preprocessing/` --- documentation preprocessing
    and retrieval resources.
-   `src/research_viz/pipeline/` --- pipeline utilities, checkpoints,
    and metrics.
-   `anvaya_website/` and `app/` --- web application components.

> Directory names and available commands can change as the project
> evolves. Check the current source tree and configuration for the exact
> entry points and setup instructions.

## Getting started

The exact setup depends on the current project configuration. At a high
level, a local development environment needs:

-   Python and the project's Python dependencies.
-   Manim and its system dependencies.
-   FFmpeg and ffprobe.
-   API credentials for the configured LLM, embedding, and TTS
    providers.

Clone the repository:

``` bash
git clone https://github.com/lgupta-mle/explanimator.git
cd explanimator
```

Then follow the dependency installation, environment-variable,
documentation-index, and run instructions in the repository's current
configuration and setup scripts.

## The goal

Research papers contain ideas that are often difficult to understand
from text alone. Paper2World aims to make those ideas easier to grasp by
turning them into something people can **see, hear, and follow**.
