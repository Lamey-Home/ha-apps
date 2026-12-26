# Git Your HASS

Keeps Home Assistant's configuration in git, synced with a GitHub repository. This page covers
setting the app up.

**A personal project, without support.** It's public so that its owner's Home Assistant can install it without a
login. It's unfinished, and it needs a YAML package and checks (CI) in the config repo that aren't published here.

## Settings

| Setting | What to put there |
|---|---|
| `repository` | The config repo's SSH address, e.g. `git@github.com:<owner>/<repo>.git` |
| `committer_name`, `committer_email` | Who commits made from HA (Push, Roll back) are by: your GitHub noreply address |
| `check_interval_minutes` | How often to check GitHub and `/config` (default 15) |
| `backup_location` | The network storage mount for deploy backups, as HA lists it; empty for HA's own storage |
| `allow_pull`, `allow_push`, `allow_discard`, `allow_rollback` | Each action's switch; all off at first |

## First start

The app makes its own deploy key and shows the public half in its log and in a notification. Add it to the
repository on GitHub (Settings > Deploy keys) with write access: Push, and the tag each Pull leaves, need it. The app retries every minute until GitHub accepts
it, then checks, and logs the result (again only when it changes, or when you press Check now; changed files by name only).

It changes `/config` only for an action whose switch is on, and only when you start that action.

## Buttons

The YAML package `git_your_hass.yaml` in the config repo's packages defines the status sensor and the
buttons. Commands can also be sent from Settings > Tools > Actions (Developer tools in older HA versions): `hassio.app_stdin` with the app's slug and
`input: check`. The others only run for a user, so they need more:

```yaml
action: hassio.app_stdin
data:
  app: 21bda03e_git_your_hass
  input:
    command: rollback   # or pull, push, discard
    tag: deploy/20270101-000100   # only for rollback, and only to go further back than the previous deploy
    user: "{{ context.user_id }}"
```

The slug is `21bda03e_git_your_hass` when installed from `https://github.com/Lamey-Home/ha-apps`, `local_git_your_hass` when
copied to the local apps folder.

**Admins only.** HA refuses the buttons and commands to anyone who isn't an admin, and that can't be turned off.
An automation runs without a user, so anyone who can set it off could start an action. That's why the app refuses
everything but Check from an automation. It says so once a day per action, however often the automation runs.
Programs that control HA from outside, such as Node-RED, are signed in as a user, so the app can't tell them from a person.

**"Only runs when a user starts it", but you did press the button?** Then the YAML package in HA is older than the app.
Put the current package in the config repo, and start that one Pull from Settings > Tools > Actions, as above.

## Updates

Installed from the app repository, HA offers each new version (Settings > Apps, or the
`update.git_your_hass_update` entity on a dashboard). Updating doesn't touch `/config`.
After an update made outside that entity (Settings > Apps, or the `ha` command), the entity can lag for up to 15
minutes: HA re-reads app versions from the Supervisor on that schedule.

Git is a trademark of Software Freedom Conservancy. This project isn't affiliated with the Git project, Home Assistant
or the Open Home Foundation.
