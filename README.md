# ConsoleIQ | Stage 79 review copy

Read [the desk review brief](REVIEW.md) first. Reviewed implementation revision \`0e3f5c294ceb4c95d532c39b7a73e063fabe7dd8\`. This repository has its own public history. Its commit differs from the implementation revision.

The [manifest](manifest.json.txt) identifies 59 inert text files, selected excerpts, placeholder substitutions and SHA-256 digests. Compare line numbers against this snapshot. Redactions, omitted code and formatting changes can affect interpretation. The private implementation, histories, operational data, dependencies and installation artifacts are excluded. This copy cannot be used to install the app.

| Review area | Starting points under source/ |
| --- | --- |
| One customer, one record family, assisted approval | scripts/guided_browser.py.txt, scripts/controlled_tab.py.txt, scripts/plan_review.py.txt |
| Baselines, updates, barriers and pulses | scripts/cockpit_plan.py.txt, scripts/cockpit_records.py.txt, scripts/record_cards.py.txt |
| Reporting and historical evidence | csconsole_myagent/manager_review.py.txt, csconsole_myagent/history_sources.py.txt, csconsole_myagent/history_chat.py.txt |
| Installation and recovery | csconsole_myagent/managed.py.txt, csconsole_myagent/release_check.py.txt, docs/STAGE_79.md.txt |

Stage 78 reviewed manager reporting, both historical sources and Ask AI, account/adoption evidence, administration and updates. Stage 79 covers offline qualification and a proposed Mac handoff. Tests in source/tests describe fictional scenarios. They do not demonstrate work-machine access or authorize any write. Links inside excerpts may reference material outside the review set.
