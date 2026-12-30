# Circulatio design

2026-12-30 · Miguel Martens · **Proposal, not approved yet**

Circulatio restarts the machines of a home cluster one at a time when an update needs it, and only goes on when the cluster is proven healthy again.

## What it does

Linux updates often need a restart, and people put it off because something might break. Circulatio does the restart safely, and stops at the first sign of trouble.

It is for a home cluster of two or more machines with k3s, and works best with three. It does not install updates itself.

## How a restart goes

1. **Notice:** a machine reports that it needs a restart.
2. **Check before:** all machines are ready, no app is being installed or updated, and the owner's chosen web addresses answer.
3. **Take the turn:** only one machine can hold the turn, so two never restart together.
4. **Empty the machine:** new apps are kept away and running apps move to the other machines.
5. **Restart.**
6. **Check after:** the machine is ready, the other machines can reach its apps, and the same web addresses answer again.
7. **Pass the turn** to the next machine.

If a check fails, Circulatio keeps the turn, leaves the other machines alone and reports the cause with a next step. It never tries the same machine more than three times in an hour (R4).

## How it fits with the other works

It needs none of them (L3), but each one gives it something to check. It only looks at the cluster and at web addresses, never inside another work.

| Work | What Circulatio does with it |
|---|---|
| Rosarium | Waits until apps that are being installed or updated are ready |
| Vas | Checks that the other machines can reach apps on the restarted machine |
| Nekyia | Opens the owner's web addresses through it, before and after |
| Sigillum | Notices when a web address comes back without a valid certificate |
| Tinctura | Restarts the machine that runs it last, because apps get their images from it |

## Who may do what

| Who | May do |
|---|---|
| Agent | See what needs a restart and why it is waiting, ask for a restart after a preview, and pause everything |
| Owner only | Resume after a pause, choose the web addresses and hours, and restart although a check fails |

An agent can never skip a check or restart two machines at once. The program itself refuses it (S1).

## First version

- **In:** the seven steps above, on Debian and Ubuntu with k3s, plus the commands that every work shares.
- **Left out:** installing updates, upgrading k3s, other Linux versions, messages to a phone, and a web page.

## Why not just kured

[kured](https://manpages.opensuse.org/Tumbleweed/kured/kured.1.en.html) already restarts one machine at a time, empties it first, keeps to set hours, and can wait for warnings from Prometheus. For many people that is enough.

Its manual describes no check that apps work again before the next machine goes, only an optional fixed wait. It also describes no preview or approval for agents. Those two things are the reason to build this.

## Riskiest part

Circulatio restarts the machine it runs on, so it must remember where it was and continue safely afterwards. Try this first, in a throwaway test with three virtual machines: cut the power at every step, and check that never more than one machine is down.

## Open questions

- **Apps with data on one machine** cannot move. Proposal: accept that they are down for a few minutes, and name them in the preview.
- **An exception to the [shared agreement](https://github.com/numinosumworks/.github/blob/main/blood/compatibility.md) is needed.** A work may only change objects that it made, but emptying a machine changes the machine's own entry in the cluster and removes running apps of others. This needs a decision record.
- **The name:** no clash was found on GitHub, npm or PyPI on 2026-12-30. Trademark registers are not checked.
