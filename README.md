# ConsoleIQ | Assisted verification review

[Read the MyAgent assignment](REVIEW.md) · [Plain text](https://raw.githubusercontent.com/rupret007/consoleiq-automation-review/main/REVIEW.md) · [File hashes](manifest.json.txt)

This public snapshot covers private implementation revision 21b7cdb106674bed738a99dcf99eda16f3869999. Public commits belong only to this review repository. Private history stays separate. Use this material for a documentation review only. Do not execute the excerpts, import these files as the product, or post private responses here.

Start with record_assist, cockpit_records and the guided session. Follow the operator review through a fresh lookup, including recovery after an interrupted confirmation. The card comparator checks proposed and prior values. The fixture implements a fictional assistant, so its behavior cannot establish service support. The tests exercise the standalone cockpit without a work login. Unknown real response shapes still need authorized confirmation.

## Selected source

- [.cursor/commands/consoleiq-guided.md](source/.cursor/commands/consoleiq-guided.md.txt)
- [.cursor/mcp.json](source/.cursor/mcp.json.txt)
- [TEAM_PLAYBOOK.md](source/TEAM_PLAYBOOK.md.txt) (excerpt with blank lines preserving line references)
- [csconsole_myagent/local_app.py](source/csconsole_myagent/local_app.py.txt) (excerpt with blank lines preserving line references)
- [docs/RECORD_CARD_GOAL.md](source/docs/RECORD_CARD_GOAL.md.txt)
- [docs/RESILIENT_BROWSER_GOAL.md](source/docs/RESILIENT_BROWSER_GOAL.md.txt)
- [scripts/automation_mcp.py](source/scripts/automation_mcp.py.txt)
- [scripts/browser_profile.py](source/scripts/browser_profile.py.txt)
- [scripts/browser_transport.py](source/scripts/browser_transport.py.txt)
- [scripts/browser_workflow.py](source/scripts/browser_workflow.py.txt)
- [scripts/cockpit_plan.py](source/scripts/cockpit_plan.py.txt)
- [scripts/cockpit_records.py](source/scripts/cockpit_records.py.txt)
- [scripts/controlled_tab.py](source/scripts/controlled_tab.py.txt)
- [scripts/guided_browser.py](source/scripts/guided_browser.py.txt)
- [scripts/plan_review.py](source/scripts/plan_review.py.txt)
- [scripts/record_assist.py](source/scripts/record_assist.py.txt)
- [scripts/record_cards.py](source/scripts/record_cards.py.txt)
- [scripts/record_fixture.py](source/scripts/record_fixture.py.txt)
- [scripts/run_controller.py](source/scripts/run_controller.py.txt)
- [tests/test_browser_workflow.py](source/tests/test_browser_workflow.py.txt)
- [tests/test_cockpit_plan.py](source/tests/test_cockpit_plan.py.txt)
- [tests/test_cockpit_records.py](source/tests/test_cockpit_records.py.txt)
- [tests/test_guided_browser.py](source/tests/test_guided_browser.py.txt)
- [tests/test_record_assist.py](source/tests/test_record_assist.py.txt)
- [tests/test_record_cards.py](source/tests/test_record_cards.py.txt)
