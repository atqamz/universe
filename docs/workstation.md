# Omarchy workstation

The workstation is expected to look like a fresh current Omarchy install plus identity, secrets, personal agent policy, and project repositories. Reinstalling does not attempt to reproduce every desktop preference.

## Bootstrap

1. Complete normal Omarchy installation and onboarding.
2. Authenticate GitHub with `gh auth login`.
3. Clone the private Vault: `gh repo clone atqamz/vault ~/vault`.
4. Run `~/vault/scripts/bootstrap-workstation` to restore personal identity and password-store.
5. Clone Universe: `git clone git@github.com:atqamz/universe.git ~/universe`.
6. Run `~/universe/agents/link` and `~/universe/agents/skills-install`.
7. Install Nix only for repositories that use it: `omarchy-pkg-add nix`, then `sudo systemctl enable --now nix-daemon.service`.
8. Install the sfx14 units and the GPU tool: `omarchy-pkg-add python-nvidia-ml-py pciutils`, `sudo install -m644 ~/universe/hosts/sfx14/*.service /etc/systemd/system/`, `sudo install -m755 ~/universe/hosts/sfx14/sfx14-warp-wireguard /usr/local/bin/`, then `sudo systemctl enable --now sfx14-power-cap.service` and `sudo systemctl enable sfx14-warp-wireguard.service`. The dGPU policy is owned by [sfx14-gpu](https://github.com/atqamz/sfx14-gpu), pinned to a release; install it and its units:

   ```sh
   tag=v0.1.0
   curl -fsSL "https://github.com/atqamz/sfx14-gpu/archive/refs/tags/$tag.tar.gz" | tar -xz -C /tmp
   src="/tmp/sfx14-gpu-${tag#v}"
   sudo install -Dm755 "$src/bin/sfx14-gpu" /usr/local/bin/sfx14-gpu
   sudo install -Dm644 "$src"/systemd/sfx14-gpu-{off,game}.service /etc/systemd/system/
   sudo systemctl daemon-reload
   sudo systemctl enable --now sfx14-gpu-off.service
   ```
9. Join the tailnet and enable remote access: `omarchy-pkg-add tailscale`, `sudo systemctl enable --now tailscaled.service`, then register against the same OAuth client pavg15 uses:

   ```sh
   sudo tailscale up --ssh --operator=$USER --advertise-tags=tag:universe \
     --auth-key "$(sops -d --extract '["tailscale-oauth"]' ~/universe/modules/nixos/secrets/tailscale-oauth.sops.yaml)?ephemeral=false"
   ```

10. Let agents drive Chrome through the Playwright MCP Bridge extension without a connect prompt, one MCP server per Chrome profile. Store the token each profile's extension shows, then register the servers:

    ```sh
    pass insert playwright/token-y2g
    pass insert playwright/token-personal
    claude mcp add -s user playwright-y2g -e PLAYWRIGHT_MCP_PROFILE_DIR_NAME=Default -- \
      sh -c 'unset GPG_TTY; PLAYWRIGHT_MCP_EXTENSION_TOKEN="$(pass show playwright/token-y2g)" exec npx -y @playwright/mcp@latest --extension'
    claude mcp add -s user playwright-personal -e "PLAYWRIGHT_MCP_PROFILE_DIR_NAME=Profile 1" -- \
      sh -c 'unset GPG_TTY; PLAYWRIGHT_MCP_EXTENSION_TOKEN="$(pass show playwright/token-personal)" exec npx -y @playwright/mcp@latest --extension'
    ```

    `PLAYWRIGHT_MCP_PROFILE_DIR_NAME` makes the server launch Chrome with `--profile-directory`, so each server always lands in its own profile even when both are open; the focused window does not matter. Agents pick a profile by tool name.

    Read the token in the server command, not in `~/.bashrc`. A `pass show` in `~/.bashrc` runs in every shell, so after each reboot every agent and terminal shell raised its own pinentry until the passphrase was cached, and the token sat in the environment of every process. `unset GPG_TTY` matters because `~/.bashrc` exports it: the server inherits the terminal Claude Code runs in, gpg-agent draws a curses pinentry under the Claude TUI where nobody can see it, and the server dies at the 60 s pinentry timeout. Without a TTY gpg-agent falls back to the graphical `gcr-prompter`.

    Any local process that can read the password-store can then control the logged-in Chrome without asking. Rotate the tokens in the extension if that stops being acceptable.
11. Stop the Unity auth broker from asking for the admin password on every launch: `sudo install -m644 ~/universe/hosts/sfx14/50-unity-auth-broker.rules /etc/polkit-1/rules.d/`. See [Unity auth broker](#unity-auth-broker).
12. Link the Hyprland overrides: `ln -sf ~/universe/hosts/sfx14/{hyprland,input,bindings}.lua ~/.config/hypr/`, then `hyprctl reload && hyprctl configerrors`. See [Hyprland overrides](#hyprland-overrides).

Do not seed `~/.config` from Universe. Let Omarchy own its defaults and migrations. Add a durable personal override only after it proves necessary, and keep its ownership separate from the Omarchy baseline. The Hyprland overrides are the one exception.

## Hyprland overrides

`hosts/sfx14/hyprland.lua`, `input.lua`, `bindings.lua`, and `monitors.lua` are symlinked into `~/.config/hypr/` so keybinding, gesture, driver, and monitor overrides survive a reinstall. They load after Omarchy's defaults; the rest of `~/.config/hypr/` stays Omarchy-owned. `hyprland.lua` sets `omarchy_preinstalled_bindings = false` because the flag must be set before the defaults load, which `bindings.lua` is too late for.

Anything Omarchy or a plugin writes into these files lands in this repository's working tree. `omarchy refresh hyprland` copies stock defaults through the symlinks, overwriting the files here; restore them with `git checkout` and keep changes committed. `monitors.lua` sets `omarchy_monitor_panel_settings = false`, so the Omarchy display panel stands down and that file alone sets every monitor. The Gigabyte runs its advertised `2560x1440` mode: a custom mode such as `2880x1620@60` is rejected by the kernel and leaves the output without signal.

## Remote access

sfx14 reaches pavg15, and is reached from the phone, over the tailnet only. Nothing is port-forwarded and no host firewall port is opened: when no direct path exists the traffic relays through DERP, which SSH tolerates. Both ends therefore have to be logged in and online on the tailnet.

Inbound SSH is Tailscale SSH, served by `tailscaled`. `sshd` stays disabled, so the machine listens on no SSH port at all and the tailnet policy alone decides who may connect.

sfx14 carries `tag:universe` and registers with the same OAuth client as pavg15, so a reinstall rejoins unattended and the node key never expires. The tag is what makes that possible: an auth key that does not expire has to come from an OAuth client, and an OAuth client can only issue keys for a tag.

An OAuth client mints ephemeral keys by default, and an ephemeral node is deleted from the tailnet shortly after it goes offline. That suits pavg15, which never goes offline, but a laptop would disappear every night, so the workstation key carries `?ephemeral=false`.

Tagging is only free on a fresh install. Re-authenticating an already registered user-owned node with `--advertise-tags` does not convert it: the coordination server creates a second machine, hands it a new tailnet IP, and names it `sfx14-1` while the stale entry keeps the name. Delete the old machine and rename the new one in the admin console afterwards.

The tag is also what grants access. A tagged node is not owned by a user, so the tailnet's `autogroup:self` SSH rule no longer covers sfx14; the rule that targets `tag:universe` does. Confirm that rule exists before tagging the machine, otherwise inbound SSH stops at the moment of re-registration. The same rule currently lets the other tailnet member's device SSH into tagged nodes, which now includes this laptop. Narrow that rule if it stops being acceptable.

Cloudflare WARP must not run MASQUE. Under MASQUE an inbound Tailscale SSH session authenticates and its small non-interactive probes complete, but the interactive channel never opens, so the client sits at "connecting" with no error and the symptom mimics a bad ACL or a stale host key. Read `journalctl -u tailscaled` and look for `starting pty command`: if probe sessions reach `Session complete` and no PTY session ever starts, the tunnel is on MASQUE.

The Zero Trust device profile pushes MASQUE and `warp-cli tunnel protocol` is a consumer-only override, so `sfx14-warp-wireguard.service` restates WireGuard whenever `warp-svc` starts. It runs at WARP start rather than on a timer because repairing is expensive: setting the preference does not move a running tunnel, the daemon brings the tunnel back up on the old protocol first, and it takes two or three reconnect cycles and about fifty seconds with no connectivity at all. A periodic timer would turn a protocol that cannot be held into a network outage every few minutes. Under systemd there is no TTY, so every `warp-cli` call needs `--accept-tos`; without it the daemon refuses each call with a message that reads like any other failure, and a reconciler that mistakes it for a stopped tunnel reports success while changing nothing.

Taildrop is the price: it only works between user-owned nodes, so tagging sfx14 ends file transfer with the phone. Use `scp` over the tailnet instead.

Verify after registration with `tailscale debug netmap`: the `SSHPolicy` principals must include the phone's tailnet IP.

## sfx14 power

The Acer Swift SFX14-72G cools badly, so the caps below limit the damage rather than fix it. The real fix is cleaning the heatsink and repasting. There is no software fan control: no `fan*_input` or `pwm*` in hwmon, `acer-wmi` exposes nothing, and there is no `platform_profile`. The fan curve belongs entirely to the Acer EC.

`sfx14-power-cap.service` writes PL1 28 W and PL2 45 W, against a firmware default of 45 W and 80 W. The firmware's own `constraint_0_max_power_uw` hint is 28 W. Sustained all-core load then sits at 74-84 C and about 2500 MHz.

PL2 has to stay above PL1. PL2 governs the 2.44 ms burst window, so a PL2 below PL1 clamps every burst harder than the sustained limit. The unit's earlier 15 W on both constraints ended up as PL1 45 W with PL2 15 W, which held all 22 threads at 727 MHz and 61 C with 50 C of thermal headroom unused, and cost a third of the frequency a 28 W cap delivers at 80 C. Video calls are a burst load and suffered most.

The unit writes both the MSR and the MMIO domain, and the effective limit is the minimum of the two. The MSR domain is the one that holds: 28 W survived a full heat cycle there. The earlier 15 W did not, and PL1 was found back at 45 W while the PL2 write from the same `ExecStart` had stuck, so a PL1 set far below the firmware's 28 W hint has to be read back rather than assumed. `thermald` owns MMIO PL1 as a cooling device and was measured moving it between 20 W and 45 W as the package temperature changed, so the MMIO write only matters when `thermald` is not running. Re-check with `grep . /sys/class/powercap/intel-rapl{,-mmio}:0/constraint_[01]_power_limit_uw` after a hot run or a suspend cycle; MMIO values moving on their own is expected, MSR values moving is not.

`sfx14-gpu` owns the dGPU policy now. `sfx14-gpu-off.service` runs `off` at boot (persistence cleared, the card waits for D3cold), and `sfx14-gpu-game.service` applies the gaming profile the retired NixOS configuration had: persistence on, graphics clocks locked to 210-1540 MHz, and a +200 MHz GPC VF offset so the locked clock runs at a lower voltage point. The offset needs `python-nvidia-ml-py`; `nvidia-smi` only exposes negative VF derate on GeForce. With nothing holding `/dev/nvidia*` and persistence off, the card sleeps in D3cold; the nvidia driver and the compositor must not open its DRM nodes (see the `AQ_DRM_DEVICES` note below).

The retired unit silently skipped itself at every boot: `/dev/nvidiactl` appears about seven seconds after the nvidia module loads, which is after systemd reaches the unit, so `ConditionPathExists` on that node was always false and the GPU ran uncapped. The tool's units condition on `nvidia-smi`, and the tool runs `nvidia-modprobe -c 0 -u` itself before it touches the card. Confirm the offset landed by reading `nvmlDeviceGetGpcClkVfOffset`; the reported maximum graphics clock also moves from 3105 to 3300 MHz when it is applied. The 1540 MHz ceiling only shows under a graphics load, not under NVENC, which runs on a separate clock domain.

The power-cap unit reapplies on resume through `WantedBy=suspend.target` plus `After=suspend.target`, because firmware restores its own defaults across a suspend cycle. The gaming unit is manual, so start it again after a suspend; the off unit runs at boot and needs no reapply.

Voltage undervolting is not possible on this machine. The OC mailbox is locked: a write of MSR 0x150 returns no fault but the offset reads back as 0 mV, with Secure Boot disabled and kernel lockdown `[none]`. The retired NixOS configuration did not undervolt either, despite the name; its `services.undervolt` block only carried RAPL limits.

The universe units are copied into `/etc/systemd/system` rather than symlinked, because `/home` is a separate mount and systemd must read them before it is available; the tool's units are installed the same way by its install command. Re-run the install after editing them here.

Power profile selection stays with Omarchy and `power-profiles-daemon`. Universe does not set it.

## sfx14 video acceleration

Omarchy's `default/hypr/nvidia.lua` exports `LIBVA_DRIVER_NAME=nvidia` on every machine that has an NVIDIA GPU. On this hybrid laptop the browser renders on the Intel iGPU (`renderD129`, i915), and `nvidia-vaapi-driver` publishes no encode entrypoint on either render node, so that default leaves every video call encoding in software. `~/.config/hypr/hyprland.lua` overrides it to `iHD` after the Omarchy defaults load. The override lives in `hosts/sfx14/hyprland.lua`; see [Hyprland overrides](#hyprland-overrides).

Measured under the 15 W cap, a 1080p30 encode cost 10.2 s of CPU in software against 0.4 s through iHD VAAPI, so for a video call the driver name was worth more than the power cap. Verify with `env | grep LIBVA_DRIVER_NAME` in a fresh session: the value only reaches applications through uwsm at session start, so a running session keeps the old one until the next login.

## Unity auth broker

The Unity CLI's auth broker (`unity --internal-auth-broker-serve`) seals its token key with systemd credentials when the machine has a TPM2: `unity doctor` reports `authBroker.sealTier linux-tpm2-systemd-creds`. It shells out to `systemd-creds encrypt|decrypt --name=unity-auth-broker-seal --with-key=host+tpm2`, and systemd gates both actions with polkit `auth_admin_keep`. The broker exits after two idle minutes, so every Editor launch starts a new one and the Omarchy polkit agent asks "Authentication is required for an application to decrypt a system credential."

`50-unity-auth-broker.rules` allows `io.systemd.credentials.encrypt` and `io.systemd.credentials.decrypt` without a password only for `atqa` in the active local session, and only when the caller's command line carries `--name=unity-auth-broker-seal` as its own argument. Every other credential operation still asks. A process running as `atqa` can claim that argument too, but it only reaches the Unity seal, whose tokens already live in that user's keyring.

The rule reads the command line with `cat -v` because `polkit.spawn` truncates its output at the first NUL, and argv in `/proc/<pid>/cmdline` is NUL-separated: a plain `cat` returns only `systemd-creds`. Test with a process whose arguments stay separate; `bash -c 'sleep 20; :' systemd-creds decrypt --name=unity-auth-broker-seal - - &` and `pkcheck --action-id io.systemd.credentials.decrypt --process $!` must exit 0, and the same check against a plain `sleep` must exit 2. Read refusals with `journalctl -b | grep 'Operator of'`, which names the action and the caller's command line.

Raising the broker's idle time with `UNITY_AUTH_BROKER_IDLE_MS` was tried and dropped: at best it keeps one broker alive across launches, so it still prompts once per boot.

## Agents

Universe owns `agents/GLOBAL.md` and the `agents/skills.ref` pin. `atqamz/skills` owns skill content. Universe does not manage harness settings.

`agents/link` symlinks `agents/GLOBAL.md` to the global file of each coding agent:

| Agent | Path | Source |
|---|---|---|
| Claude Code | `~/.claude/CLAUDE.md` | [memory](https://code.claude.com/docs/en/memory) |
| Codex | `~/.codex/AGENTS.md` | [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) |
| OpenCode | `~/.config/opencode/AGENTS.md` | [instructions](https://opencode.ai/docs/rules/) |
| omp | `~/.omp/agent/AGENTS.md` | [context files](https://github.com/can1357/oh-my-pi/blob/main/docs/context-files.md) |
| Antigravity | `~/.gemini/AGENTS.md` | [rules](https://antigravity.google/docs/rules-workflows) |
| pi | `~/.pi/agent/AGENTS.md` | [context files](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/configuration.md#context-files) |

There is no `~/AGENTS.md`: Codex and OpenCode also read `AGENTS.md` from the folder they work in or its parents, so a copy in `$HOME` would load the same rules twice. `agents/link` removes the `~/AGENTS.md` link, the `~/CODING.md` link, the unedited bootstrap files and the OpenCode `instructions` entry that earlier versions added.

`agents/skills-install` installs the `atqamz/skills` release pinned in `agents/skills.ref` with `gh skill` into `~/.agents/skills`, `~/.claude/skills`, and `~/.config/opencode/skills`. Codex and omp read `~/.agents/skills`. It installs over the old copies and removes the skills that the pinned release no longer has only after every install succeeded. A file that a release drops from a skill it keeps stays until the skill folder is deleted.

`gh skill` injects source metadata and treats pinned skills as fixed. `gh skill update` skips them; bump `agents/skills.ref` and rerun `agents/skills-install` to move. To change skill content, open a pull request in `atqamz/skills`; `ci.yaml` checks it, and a green `main` lets `cd.yaml` publish `v0.3.<run-number>` automatically, then bump the pin here.

Project-specific instructions belong in the project's `AGENTS.md`. Claude Code reads `AGENTS.md` natively; do not add a `CLAUDE.md`.
