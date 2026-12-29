# Polyabyss — a council of psychology schools

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25741084.svg)](https://doi.org/10.5281/zenodo.25741084)

[Русский](README.md) · **Open the universe in your browser:** https://fearlesscookielab.github.io/polyabyss/ · [Hugging Face](https://huggingface.co/spaces/FearlessCookie/polyabyss)

Polyabyss ("many-faced abyss") looks at one case through ten schools of psychology at once and grounds every view in books and open research rather than a model's general knowledge.

Two doors into one map:

1. **Psychologist's assistant.** A practitioner describes a case (typed or dictated). The council answers: the key question about the client, how each school sees it and what to ask, a technique, when to refer to a doctor, what research predicts (outcome figures with links), where the schools disagree, and a safety scale. A judge scores the answer on 7 items, and the practitioner scores it blind, so the system learns from the professional.
2. **Auditing mental-health AI bots.** A company brings its bot's answer; the map shows which schools and risks the bot missed and how to answer better.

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

The case council, bot auditing and key-based access to the map for your own systems run in the private version. For clinics, services and teams building mental-health AI assistants: write via this repository's [Issues](https://github.com/FearlessCookieLab/polyabyss/issues).

## How to cite

Fearless Cookie. (2026). *Polyabyss: a multi-school knowledge map of psychology (demo showcase, RU/EN/AR)*. Zenodo. https://doi.org/10.5281/zenodo.25741084

## License

Showcase (page and images): [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — view, share and link with attribution, non-commercial. The system's code, knowledge base and book texts are not part of this repository.

Author: Fearless Cookie, clinical psychologist.
