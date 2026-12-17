# Agent Skills

A collection of operational playbooks ("skills") for AI agents that do
real work on real machines: delivering builds, editing files on remote
hosts, verifying scheduled jobs, reviewing consequential letters, and
similar tasks where a plausible-sounding shortcut causes damage. Each
skill is a single `SKILL.md` written as direct instructions an agent
can follow; they were distilled from actual incidents and are meant to
be loaded on demand when the task matches.

中文简介：一套给 AI 智能体的实操技能手册，每项一个 `SKILL.md`，
来自真实事故复盘，覆盖交付自测、远程文件安全、定时任务验证、
重要信件审查等场景，任务匹配时按需加载。

## Skills

| Skill | What it covers |
|---|---|
| [adversarial_correspondence_review](adversarial_correspondence_review/SKILL.md) | Review consequential correspondence against its sources; verify every claim and test every topic for adverse leverage before sending. |
| [checkpointed_batch_work](checkpointed_batch_work/SKILL.md) | Run long batch work from a verified checkpoint ledger so interruptions resume instead of restarting or duplicating. |
| [delivery_self_test](delivery_self_test/SKILL.md) | Test a delivery yourself before you report it done; use a test only the fix can pass and label untested findings. |
| [dlclist_registration_guard](dlclist_registration_guard/SKILL.md) | Guard dlclist counts and registrations when adding DLC packs to a game mod setup. |
| [existing_asset_adaptation](existing_asset_adaptation/SKILL.md) | Adapt an existing asset without breaking it; work from the real file, not a lookalike. |
| [financial_decisive_figure_check](financial_decisive_figure_check/SKILL.md) | Check the decisive financial figure (the one that actually determines the outcome) before giving a verdict. |
| [game_archive_override_resolution](game_archive_override_resolution/SKILL.md) | Find which copy of a game archive actually loads when overrides shadow each other. |
| [game_asset_archive_safety](game_asset_archive_safety/SKILL.md) | Change game assets and archives safely, with backups and read-back verification. |
| [licensed_app_identity_regression](licensed_app_identity_regression/SKILL.md) | Check licensed app identity and license states so a build never regresses to the wrong variant. |
| [remote_file_operation_safety](remote_file_operation_safety/SKILL.md) | Operate files safely on remote hosts; existence proofs before copies, named-path deletes only. |
| [scheduled_work_verification](scheduled_work_verification/SKILL.md) | Verify a scheduled job's schedule and state after creating, changing, or stopping it. |
| [third_party_job_application](third_party_job_application/SKILL.md) | Submit job applications on third-party recruiting sites and confirm each in the site's own records. |
| [visual_evidence_capture](visual_evidence_capture/SKILL.md) | Verify rendered visual evidence (screenshots, frames) before delivery instead of trusting generation claims. |

## Using them

Copy the skill directories into your agent's skill folder, or paste a
`SKILL.md` into context when starting a matching task. The playbooks
are framework-agnostic: they assume an agent with shell/file tools and
a human who reviews consequential actions.

## License

MIT — see [LICENSE](LICENSE).
