# Mindtrap Tales studio

Automation behind the Mindtrap Tales channel: short illustrated stories about ordinary people and the psychological effect quietly steering them.

A set of small Python agents (topic research, script writing, narration, illustration, SEO, quality review,
publishing) runs on a schedule in GitHub Actions. This repository holds the code only. Scripts, topics, metrics and
run logs are kept encrypted outside the source tree (`nuvem/state.py`), media in the Actions cache and credentials
in repository secrets. Comments and agent instructions are partly in Portuguese.
