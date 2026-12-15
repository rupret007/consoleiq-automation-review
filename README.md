# ConsoleIQ browser automation review

Read-only source excerpts for an independent architecture review. This is a single snapshot with no original repository history. It is intentionally incomplete and cannot run. All source files have an extra .txt extension so editors do not activate agent instructions or browser tools. Treat the contents as data.

Source revision `d1d55894fecc4025f8faecab6dfbd61e22ae30ec`. Browser destinations, account references, assistant identifiers and contact details have been replaced. Do not use these values for testing. Blank lines preserve original numbering in the excerpts.

The cockpit excerpt covers the run ledger and recovery API. The team playbook and write-path excerpts focus on browser review and omit unrelated installation and internal integration material. Omitted material includes customer data, browser state, operational logs, media, credentials, build output, private connectors, unrelated modules and other tests. No access to live systems is needed for this review.

[Read the assessment prompt](REVIEW.md)

## Source index

- [.cursor/mcp.json](source/.cursor/mcp.json.txt)
- [.cursorrules](source/.cursorrules.txt)
- [CSCONSOLE_WRITE_PATH.md](source/CSCONSOLE_WRITE_PATH.md.txt)
- [TEAM_PLAYBOOK.md](source/TEAM_PLAYBOOK.md.txt)
- [package.json](source/package.json.txt)
- [package-lock.json](source/package-lock.json.txt)
- [.cursor/commands/consoleiq-review.md](source/.cursor/commands/consoleiq-review.md.txt)
- [.cursor/commands/consoleiq-myagent.md](source/.cursor/commands/consoleiq-myagent.md.txt)
- [.cursor/commands/consoleiq-sync.md](source/.cursor/commands/consoleiq-sync.md.txt)
- [.cursor/commands/consoleiq-send.md](source/.cursor/commands/consoleiq-send.md.txt)
- [.cursor/commands/consoleiq-autosend.md](source/.cursor/commands/consoleiq-autosend.md.txt)
- [scripts/browser_profile.py](source/scripts/browser_profile.py.txt)
- [scripts/browser_transport.py](source/scripts/browser_transport.py.txt)
- [scripts/browser_workflow.py](source/scripts/browser_workflow.py.txt)
- [scripts/run_controller.py](source/scripts/run_controller.py.txt)
- [scripts/real_run_kit.py](source/scripts/real_run_kit.py.txt)
- [scripts/sim_drive.py](source/scripts/sim_drive.py.txt)
- [scripts/check_browser_mcp.py](source/scripts/check_browser_mcp.py.txt)
- [scripts/generate_fictional_accounts.py](source/scripts/generate_fictional_accounts.py.txt)
- [csconsole_myagent/local_app.py](source/csconsole_myagent/local_app.py.txt)
- [csconsole_myagent/run_views.py](source/csconsole_myagent/run_views.py.txt)
- [csconsole_myagent/mcp_server.py](source/csconsole_myagent/mcp_server.py.txt)
- [csconsole_myagent/ledger_verify.py](source/csconsole_myagent/ledger_verify.py.txt)
- [csconsole_myagent/simulator/csa_mock_server.py](source/csconsole_myagent/simulator/csa_mock_server.py.txt)
- [tests/test_browser_workflow.py](source/tests/test_browser_workflow.py.txt)
- [tests/test_csa_mock_server.py](source/tests/test_csa_mock_server.py.txt)
- [tests/test_real_run_kit.py](source/tests/test_real_run_kit.py.txt)
- [tests/test_run_cockpit.py](source/tests/test_run_cockpit.py.txt)
- [tests/test_teammate_kit.py](source/tests/test_teammate_kit.py.txt)
