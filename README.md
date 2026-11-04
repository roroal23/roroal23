## Rodrigo Najar

CS student at UPM · Research trainee at the [Ontology Engineering Group (OEG)](https://oeg.fi.upm.es)

I build infrastructure for evaluating language models at scale: serving them,
running experiments end to end, and making every result reproducible.

### What I'm working on

A framework for evaluating LLMs on large datasets, built with the team at OEG
(private). We currently apply it to grammatical error detection, but nothing
in its design is task-specific.

- One declarative YAML, validated with Pydantic, defines an experiment:
  dataset, prompt, sampling, evaluators and the models to compare
- Models served locally with vLLM or called through provider APIs, all behind LiteLLM
- Built for large datasets: streamed input, async worker pools for inference
  and evaluation, and resumable jobs
- Pluggable evaluators, from keyword matching to LLM-as-a-judge with structured outputs
- Reproducible by design: pinned model revisions, dataset fingerprints,
  captured git commit, a manifest per run and MLflow tracking per phase
- Runs on a single GPU workstation or as SLURM jobs on HPC clusters
- Design documented in ~80 architecture decision records

**Interests:** HPC · systems programming · NLP · LLM evaluation

**Languages:** Python · C · C++ · Java
**Tools:** vLLM · LiteLLM · MLflow · Hugging Face · Pydantic · asyncio · SLURM · pytest · uv

Member of IEEE-HKN (Nu Beta Chapter, UPM)

[LinkedIn](https://linkedin.com/in/rodrigonajar) · Madrid, Spain
