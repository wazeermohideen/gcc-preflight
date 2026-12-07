# gcc-preflight

**Status: planned, not built yet.** This repository is a placeholder for a free, open-source preflight checker for Power Platform solutions headed to GCC, GCC High, or DoD. There is no code to install or run yet. Star or watch the repo to follow progress.

Demand-test page and waitlist: <https://gcc-preflight.vercel.app>

## The problem

A Power Platform solution built in commercial (or in GCC) can fail when it is imported into GCC, GCC High, or DoD:

- a connector in the solution is not available in the target cloud;
- a flow still points at a commercial endpoint such as `graph.microsoft.com` instead of `graph.microsoft.us`;
- an environment variable or connection reference is missing, so the import stops or prompts;
- connectors are split across data-policy (DLP) groups, so the import fails policy evaluation.

Teams usually find out during the import, by unpacking the solution and checking by hand, or by keeping spreadsheet checklists.

## The no-upload promise

This tool is designed to run **on your side**:

- **Runs locally or in your own pipeline.** Your workstation, or a step in your own Azure DevOps, GitHub Actions, or Power Platform pipeline.
- **Reads exported solution files only.** Point it at a solution `.zip` you exported, or at an unpacked folder. It does not connect to a live Dataverse environment.
- **No tenant sign-in.** No credentials, no OAuth, no app registration.
- **Works offline and air-gapped.** Once you have the tool and its rule list, it does not need a network connection.
- **Nothing is sent anywhere.** There is no upload to us, ever. That matters when solutions may contain CUI or fall under ITAR or CMMC controls.

## Planned usage (planned, not built yet)

Nothing below works today. It shows how the tool is meant to be used once it exists.

**Command line (planned):**

```powershell
# Planned, not built yet
git clone https://github.com/wazeermohideen/gcc-preflight.git
cd gcc-preflight
./gcc-preflight.ps1 -SolutionPath .\NorthwindFieldIntake_2_3.zip -TargetCloud GCCHigh
```

**GitHub Actions step (planned):**

```yaml
# Planned, not built yet
- name: GCC preflight check
  run: ./gcc-preflight.ps1 -SolutionPath ./solutions/MySolution.zip -TargetCloud GCCHigh -Format sarif
```

**Azure DevOps step (planned):**

```yaml
# Planned, not built yet
- powershell: ./gcc-preflight.ps1 -SolutionPath $(Build.SourcesDirectory)/solutions/MySolution.zip -TargetCloud DoD
  displayName: GCC preflight check
```

Target clouds: `GCC`, `GCCHigh`, `DoD`. Planned report formats: Markdown, and SARIF for pipeline annotations.

## Sample report

> **SAMPLE / SYNTHETIC.** This report is made up to show the planned output. The solution, flows, and findings are fabricated and do not come from any real tenant or solution.

```text
GCC Solution Readiness Grader · SAMPLE / SYNTHETIC
Solution: Northwind Field Intake 2.3 (fabricated demo package)
Target cloud: GCC High · Scanned: 7 Dec 2026 · Result: Not ready
Ran locally. No tenant credentials. No file left this environment.

Summary: 2 high · 2 medium · 0 low

[HIGH] Connector parity
  Microsoft To-Do (Business) is not available in GCC High
  Flow Notify-Approvers uses connector shared_todo-business. The official connector
  matrix lists this connector for Commercial and GCC only, not GCC High or DoD.

[HIGH] Commercial endpoint
  Hardcoded commercial Graph URL
  Flow Get-UserLicenses calls https://graph.microsoft.com/v1.0/users.
  GCC High requires https://graph.microsoft.us.

[MEDIUM] Environment variable
  Environment variable GraphBaseUrl has no value
  Declared in the solution but empty in the package. Import will prompt or fail
  unless a deployment settings file supplies it.

[MEDIUM] DLP boundary
  HTTP and Dataverse used in the same flow
  Flow Sync-Intake combines shared_commondataserviceforapps with shared_webcontents.
  A strict DLP policy may block this pairing in a government environment.
```

## Roadmap

See [ROADMAP.md](ROADMAP.md) for the first planned rules.

## Get notified

- Join the waitlist: <https://gcc-preflight.vercel.app>
- **Star or watch this repo** to follow progress.

## Contributing

Issues and pull requests are welcome once there is code. For now, the most useful contribution is telling us which GCC, GCC High, or DoD import problem you have run into. Please describe it in an issue, and **do not attach solution files** or anything from a government tenant.

## Disclaimer

This is an independent community project and is not affiliated with or endorsed by Microsoft. Cloud availability changes over time. Always confirm against Microsoft's official [Government Cloud Feature Availability](https://download.microsoft.com/download/2/3/2/232f775f-4060-4546-be2c-c62e3ea004df/Microsoft%20Business%20Application%20Feature%20Availability%20-%20USGOV.pdf) and the per-connector availability tables.

## License

[MIT](LICENSE)
