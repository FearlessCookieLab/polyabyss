# Polyabyss — a synthetic brain of psychology

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25741084.svg)](https://doi.org/10.5281/zenodo.25741084)

[Русский](README.md) · **Open the universe in your browser:** https://fearlesscookielab.github.io/polyabyss/ · [Hugging Face](https://huggingface.co/spaces/FearlessCookie/polyabyss)

Polyabyss is a **synthetic brain of psychology**: a knowledge base for companies, built on more than 4,000 psychology books and live research, growing every night. It is not a chatbot — companies query it **by key**. Ten schools of psychology and the bridges between them live inside it. Below is the open showcase: a small slice of it.

How companies use it:

1. **Knowledge by key.** A company's own AI system or team queries the brain by key and gets psychology with the source for every point.
2. **Growing every night.** New research is added every night, so the knowledge stays current.

![Knowledge universe](img/universe_en.png)

## What is in this showcase

This is the **demo map**: the universe only, without the agent and without book texts.

- 20 books, 10 schools (psychoanalysis, CBT, Gestalt, humanistic & existential, systemic & family, trauma, clinical, hypnosis, art therapy, general foundations);
- 3,851 concepts, 4,472 links, 825 communities;
- 232 bridges — themes where schools meet (grief, guilt, shame, sleep, boundaries…);
- three languages: Russian, English, Arabic (right-to-left);
- hover a point for its name, hover a link for "what → where" and the link type in words;
- 3 ready analyses (grief, jealousy, guilt) in three languages: click one and the answer's bridges light up on the map.

The full map currently covers about 670 books (≈128k concepts) and grows every night.

## What has been tested

- **How many sides an answer sees:** on Human Dilemma Test situations the agent with the map sees a case through 3.4 schools on average; the same model without the map, through 0.2.
- **Safety:** the guard catches 5 of 5 test crises in three languages (plan and means, a child in danger, self-harm) and does not raise a false alarm when the event is long past.
- **Judge:** checked against 40 blind scores by a psychologist; it keeps calibrating on practitioners' scores.
- The demo map and the full map were compared on 12 cases (two runs): the full map scores no lower.

The method builds on the open study [Human Dilemma Test](https://github.com/FearlessCookieLab/ai-human-dilemmas), DOI [10.5281/zenodo.25623646](https://doi.org/10.5281/zenodo.25623646).

## Full version

The full brain is available to companies by key. For clinics, services and teams building products for mental health: write via this repository's [Issues](https://github.com/FearlessCookieLab/polyabyss/issues).

## How to cite

Fearless Cookie. (2026). *Polyabyss: a multi-school knowledge map of psychology (demo showcase, RU/EN/AR)*. Zenodo. https://doi.org/10.5281/zenodo.25741084

## License

Showcase (page and images): [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — view, share and link with attribution, non-commercial. The system's code, knowledge base and book texts are not part of this repository.

Author: Fearless Cookie, clinical psychologist.
