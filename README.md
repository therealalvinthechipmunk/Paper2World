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
  An animated explanation of
  <a href="https://arxiv.org/abs/2210.02747">
    <strong>Flow Matching for Generative Modeling</strong>
  </a>
  <br>
  <em>The foundation behind diffusion models.</em>
</p>

## How Paper2World Works

Paper2World uses a multi-agent pipeline to transform research papers into narrated, animated explanations.

### 1. PDF Understanding & Lesson Generation
An LLM analyzes the uploaded research paper, identifying its key concepts, mathematical formulations, methodology, and findings. It converts them into a structured lesson plan containing core insights, visual metaphors, running examples, and narration.

Three difficulty levels — Easy, Medium, and Hard — adapt the depth and complexity of explanations.

### 2. LLM-as-Judge
A separate evaluator assesses the generated lesson against six criteria, including conceptual clarity, meaningful visual metaphors, mathematical intuition, consistency of examples, animation potential, and narration quality.

Failed evaluations trigger feedback-driven regeneration, with up to three attempts.

### 3. Manim Code Generation & Documentation RAG
A dedicated LLM agent translates each lesson segment into executable Python animations using [Manim](https://www.manim.community/).

To reduce API hallucinations, the system uses a documentation-based RAG pipeline:
- Manim documentation is chunked and embedded using OpenAI `text-embedding-3-large`.
- Embeddings are stored in ChromaDB.
- Rendering errors trigger semantic retrieval of relevant documentation.
- Retrieved examples and API references are injected into subsequent code-generation attempts.

### 4. Parallel Narration & Audio Synchronization
Narration is generated using Gemini TTS through OpenRouter, with OpenAI TTS as an alternative.

The narration is split into sentence-level beats. Each audio segment is measured to establish precise timing metadata, which guides animation durations.

### 5. Rendering & Video Synchronization
Manim renders individual animation segments. FFmpeg and ffprobe measure and synchronize video and audio durations through playback-speed adjustments, frame freezing, or trimming before concatenating everything into the final MP4.

### 6. Pipeline Parallelism & Streaming
A four-worker `ThreadPoolExecutor` overlaps code generation, rendering, and synchronization across segments.

Completed segments become available to the frontend as soon as they're ready, rather than waiting for the entire video.

Server-Sent Events (SSE) stream pipeline progress to the React frontend, while checkpoints allow completed work to be reused after interruptions.

### Key Engineering Highlights
- **Multi-agent architecture:** Separates educational reasoning, quality evaluation, code generation, and narration.
- **Retrieval-Augmented Generation:** Grounds animation code generation in actual Manim documentation.
- **Pipeline parallelism:** Reduces time to first watchable content.
- **Beat-level synchronization:** Aligns narration with visual explanations using measured audio durations.
- **Fault tolerance:** Retries, checkpoints, and reusable intermediate outputs.

## Design

<p align="center">
  <img src="Paper2World Research Pipeline.png" alt="Architecture" width="100%">
</p>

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

    ## Final  result with audio
<!DOCTYPE html>
<html>
<head>
    <title>Paper2World Demo</title>
</head>
<body>
    <h2>Paper2World – Final Result with Audio</h2>

    <iframe
        src="https://drive.google.com/file/d/1DxpCsY53gYgYVYBlDAzBjl05AlTLPf1n/preview"
        width="900"
        height="506"
        allow="autoplay"
        allowfullscreen>
    </iframe>
</body>
</html>
