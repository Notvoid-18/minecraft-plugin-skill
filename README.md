# Minecraft Plugin Engineering Skill: AI Skill for Paper, Spigot & Minecraft Java Plugin Development

An AI skill that plans, builds, tests, and documents clean Minecraft Java plugins for **Paper**, **Spigot**, and **Bukkit**-compatible servers. It works like a careful senior plugin developer: it plans first, uses maintained libraries instead of reinventing them, edits only the files it needs, tests each change, and documents what was done.

**Suggested GitHub topics:** `minecraft`, `minecraft-plugin`, `paper`, `paper-plugin`, `spigot`, `bukkit`, `minecraft-server`, `java`, `ai-skill`, `claude-skill`, `plugin-development`, `mockbukkit`

## Features

- **Plan before code.** Every change starts with a written plan listing the allowed files, dependencies, and test steps.
- **Super mode.** One pipeline for a full plugin or feature: recon, plan, dependency search, implementation, testing, review, documentation, and a final report.
- **Library-first.** Checks the platform API and maintained libraries before writing custom code.
- **Scope control.** Flags any file changed outside the plan, with or without git.
- **Clean-code checks.** Flags risky patterns such as `Thread.sleep` on the main thread, `System.out`, broad `catch` blocks, and legacy `ChatColor`.
- **Honest test reporting.** Names the highest test tier actually reached. A compile is never reported as a runtime test.
- **Per-request documentation.** A session log records each request, its changes, its tests, and what was not tested.
- **Config migration and porting guides.** Versioned config upgrades, and a Spigot-to-Paper porting guide.

## Installation

Paste this into your AI assistant:

> Install the skill from https://github.com/Notvoid-18/minecraft-plugin-skill.git

**Manual install:** download the repository as a zip, extract the `minecraft-plugin-engineering` folder, and place it in your assistant's skills directory or upload it where your environment accepts skills.

**Requirements:**
- Bash, for the scripts.
- Java and the project's build tool (Maven or Gradle), for building and live-server tests.
- A Paper server jar, if you want live-server tests. Download it from the official PaperMC site and verify its checksum.

## Usage

Ask in plain language:

- "Make a Paper plugin that gives a kit on `/kit` with a 24-hour cooldown."
- "My plugin throws an NPE when a player disconnects during a GUI click. Fix it."
- "Port this Spigot plugin to Paper 1.21."
- "Super mode: plan, build, test, and document a shop plugin."

For a feature, the assistant writes a plan from `templates/feature-spec.md`, takes a snapshot of the project, implements the change, runs the checks, and reports results in the final-report format.

## Scripts

```bash
# Record the project state before editing
bash scripts/snapshot.sh ./my-plugin /tmp/before.sha

# After editing, flag any file outside the plan
bash scripts/check-scope.sh --before /tmp/before.sha --root ./my-plugin -- src/main/java/Kit.java config.yml

# Static clean-code and safety checks (exits 1 on errors)
bash scripts/check-metrics.sh ./my-plugin/src

# Build and run tests (Maven or Gradle, wrapper or installed)
bash scripts/verify-project.sh

# Start a disposable Paper server with your plugin and check its log
bash scripts/run-test-server.sh \
  --paper ./paper-1.21.x.jar \
  --plugin ./my-plugin/build/libs/my-plugin.jar \
  --work /tmp/test-server \
  --accept-eula \
  --expect "Enabled MyPlugin"
```

Notes on `run-test-server.sh`:
- You must read the Minecraft EULA yourself before passing `--accept-eula`.
- `--work` must be an empty or new directory. The script refuses to use an existing one.

Scope checking works without git when you take a snapshot first. Without a snapshot, `check-scope.sh` uses git.

## Testing tiers

Every test report names the highest tier reached:

| Tier | What it checks | Needs |
|---|---|---|
| 0 | Static review, `check-metrics.sh`, `check-scope.sh` | Bash |
| 1 | Compile with the project's build | JDK, Maven or Gradle |
| 2 | Unit tests on plugin logic | Tier 1 plus test dependencies |
| 3 | MockBukkit tests on the matching API version | Tier 2 plus MockBukkit |
| 4 | Live Paper server via `run-test-server.sh` | Java and a Paper jar |

## Testing status

- **Author report:** the author reports testing the skill on a real Paper server with good results. Test logs with server version, Java version, and dates are recommended for each release (see `templates/test-report.md`).
- **Script self-test:** `bash evals/script-selftest.sh` passes 10 of 10 tests on the scripts, using fake Java and Maven. It checks script logic, not plugins.
- **Fixture check:** the metrics checker flags 7 of the 9 planted issues in `evals/fixture/`. The remaining 2 require code review.
- **Not yet recorded in this repo:** trigger-case runs (`evals/trigger-cases.md`), assistant review against the fixture, and PowerShell script runs (`verify-project.ps1`).

To contribute results, see `evals/README.md`.

## Repository layout

```
minecraft-plugin-engineering/
├── SKILL.md                    # Main instructions for the assistant
├── README.md
├── LICENSE
├── references/                 # Guides the assistant reads for each task
│   ├── super-mode.md
│   ├── checklist.md
│   ├── common-bugs.md
│   ├── api-matrix.md           # Version-dependent APIs (marked VERIFY)
│   ├── dependency-selection.md
│   ├── dependency-shortlist.md
│   ├── security.md
│   ├── config-migration.md
│   ├── spigot-to-paper.md
│   ├── code-style.md
│   ├── sandbox-testing.md
│   ├── documentation-standard.md
│   └── tooling-guide.md
├── scripts/
│   ├── snapshot.sh
│   ├── check-scope.sh
│   ├── check-metrics.sh
│   ├── verify-project.sh
│   ├── verify-project.ps1
│   └── run-test-server.sh
├── templates/
│   ├── feature-spec.md
│   ├── plan-fix.md
│   ├── session-log.md
│   ├── session-log-example.md
│   ├── test-report.md
│   └── CHANGELOG.md
└── evals/
    ├── README.md
    ├── trigger-cases.md
    ├── fixture/                # Java file with 9 known planted issues
    ├── fixture/EXPECTED.md     # Answer key
    └── script-selftest.sh
```

## Known limitations

- Some Paper and Folia API details are marked VERIFY in `references/api-matrix.md` and should be checked against the Javadoc for your target version.
- The dependency shortlist lists candidates to evaluate, not current recommendations.
- Results from the author's live-server testing are not yet published as logs in this repository.

## Contributing

Changes that claim better quality should come with evidence: a test report, a fixture result, a trigger-case run, or a live-server log. Mark anything unverified as VERIFY rather than stating it as fact.

## License

MIT License. See [LICENSE](LICENSE) for details.
