---
title: "Backing Up iCloud Photos Directly to a Synology NAS With icloudpd"
date: 2027-01-01
description: "Synology Photos on DSM has no iCloud downloader like the one BeePhotos has on a BeeStation. icloudpd in Container Manager does that job on a DS420j, with one Compose project per Apple Account. Sign-in goes through an SSH tunnel that DSM refuses at first. A Task Scheduler check emails when a backup stalls, and a Personal Space re-index makes the photos show up."
tags: ["tech", "synology", "icloud", "docker", "backup", "home-lab"]
---

I had just set up a BeeStation for a client and watched BeePhotos pull an iCloud library down on its own. Naturally, I figured my own DS420j could do the same thing. DSM has **Synology Photos**, but the BeePhotos iCloud downloader isn't part of it. The phone app can upload the camera roll, which is a different job. I wanted the NAS to pull the archive directly from iCloud and keep checking for new photos even when the phone was elsewhere.

If you're here because Synology Photos has no iCloud import, the missing piece is [icloudpd](https://github.com/icloud-photos-downloader/icloud_photos_downloader). It runs on the NAS in **Container Manager** and writes original photos and videos into a folder that Synology Photos shows in Personal Space. The phone comes into play for Apple's sign-in approvals. The actual downloads run on the NAS.

The rest of this post is the Compose file, the SSH tunnel that DSM refused to carry, and an Apple account lockout. After those come an alert email that didn't send and a list of what I did and didn't verify.

## Before You Connect Anyone Else's Account

This setup assumes a family or other trusted group. Each person should agree to the backup and understand that **the NAS administrator can browse their backed-up photos and videos**. Each Apple Account gets its own directory, but in this setup all those directories sit inside the administrator's Synology Photos Personal Space. The administrator can see both the photos in Synology Photos and the original files in File Station.

Separate directories keep the archives organized. They don't keep anyone out. If family members need separate day-to-day access, use separate DSM users and home folders. The NAS administrator can still reach those files through administrative privileges. Family Sharing membership alone doesn't grant permission to back up someone else's library.

## The Setup That Worked

Synology officially added Container Manager support for the DS420j; see [the DS420j Container Manager release notes](https://www.synology.com/en-us/releaseNote/ContainerManager?model=DS420j). Check Package Center for Container Manager on your model and DSM version. My unit ran Docker 24.0.2 and the ARM64 build of `icloudpd/icloudpd:1.37.1`, which is the only version I used.

There were two Apple Accounts to back up, and I wanted both archives under one DSM user. icloudpd [supports multiple accounts in one process](https://icloud-photos-downloader.github.io/icloud_photos_downloader/authentication.html#using-multiple-accounts-and-config). I ran one project per account anyway, each with its own session directory and output folder. That paid off when one account authenticated and the other needed troubleshooting. Both archives have their own folders under the administrator's Personal Space, and Synology documents [the folder paths Synology Photos uses](https://kb.synology.com/en-au/DSM/help/SynologyPhotos/managing_photos?version=7).

On my NAS, the destination paths were under `/volume1/homes/<dsm-user>/Photos/iCloud Archive/`. Confirm the actual volume and home directory on yours. Create a destination folder and a separate private session folder for each project before deploying. Keep the session folders outside Synology Photos and accessible only to the administrator and the container.

Here's a Compose example for the first account. Substitute the actual NAS paths, time zone, and Apple Account email. For the second project, use `icloudpd-two` as the project name, change both host paths and the email, and set the host port to `18081`.

```yaml
services:
  icloudpd:
    image: icloudpd/icloudpd:1.37.1
    restart: unless-stopped
    environment:
      TZ: Etc/UTC
    ports:
      - "127.0.0.1:18080:8080"
    volumes:
      - type: bind
        source: "/volume1/homes/your-dsm-user/Photos/iCloud Archive/account-one"
        target: /photos
        bind:
          create_host_path: false
      - type: bind
        source: /volume1/docker/icloudpd-one/session
        target: /session
        bind:
          create_host_path: false
    command:
      - icloudpd
      - --username
      - first-account@example.com
      - --directory
      - /photos
      - --cookie-directory
      - /session
      - --password-provider
      - webui
      - --mfa-provider
      - webui
      - --size
      - original
      - --file-match-policy
      - name-id7
      - --watch-with-interval
      - "3600"
      - --log-level
      - info
      - --no-progress-bar
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

This uses icloudpd's default **Copy** mode, one of its [operation modes](https://icloud-photos-downloader.github.io/icloud_photos_downloader/mode.html). It checks for new items every hour after the initial run. There are no deletion options or date filters. Deleting an item in iCloud leaves the NAS copy intact.

The configuration includes original-size photos, videos, and the video component of Live Photos. Think of it as an archive of media files. If you depend on a separate iCloud Shared Photo Library, verify its coverage explicitly; the icloudpd reference covers [asset selection and libraries](https://icloud-photos-downloader.github.io/icloud_photos_downloader/reference.html). Apple's album organization and edit history need their own verification before you reduce iCloud storage.

## Getting the Containers Running

I used SSH and Compose to deploy the two projects. The NAS accepted my SSH key, but the DSM administrator still needed elevation to talk to Docker. On this NAS the CLI was located at `/var/packages/ContainerManager/target/usr/bin/docker`. I verified the SSH host key against the fingerprint on the NAS before connecting, and used an administrator-authorized sudo rule scoped to that executable.

Docker access is effectively root access. Remove a temporary sudo grant after deploying and verifying the projects.

On the NAS, create the bind-mount directories as the DSM user whose Personal Space will hold the archives. Adjust the example paths to match both Compose files. Check that the NAS permissions on the session folders limit access to that user and administrators.

```bash
photos="/volume1/homes/your-dsm-user/Photos/iCloud Archive"
for entry in one two; do
  project_dir="/volume1/docker/icloudpd-$entry"
  mkdir -p "$photos/account-$entry" "$project_dir/session" || exit 1
  chmod 700 "$project_dir" "$project_dir/session" || exit 1
done
```

Save each configuration as `compose.yaml` in its project directory. Validate both files and start the projects from those directories.

```bash
docker=/var/packages/ContainerManager/target/usr/bin/docker
for entry in one two; do
  project="icloudpd-$entry"
  (
    cd "/volume1/docker/$project" &&
    sudo "$docker" compose -p "$project" config --quiet &&
    sudo "$docker" compose -p "$project" up -d &&
    sudo "$docker" compose -p "$project" ps
  ) || exit 1
done
```

## Getting Through Apple Sign-In

I first tried entering credentials through `docker attach`. It connected without giving me a usable prompt. So I switched to icloudpd's [Web UI](https://icloud-photos-downloader.github.io/icloud_photos_downloader/webui.html), which has no login of its own. I kept each published port on the NAS's loopback interface and reached it from a Mac through an SSH tunnel.

Loopback is a weaker fence here than it sounds. Docker Engine versions before 28.0.0, including the 24.0.2 I used, have a [documented caveat in port publishing](https://docs.docker.com/engine/network/port-publishing/). Other devices on the same local network segment may be able to reach ports published to loopback. Use a trusted network segment or a Docker release with the fix before entering credentials.

```bash
ssh -NT -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:18080:127.0.0.1:18080 \
  -L 127.0.0.1:18081:127.0.0.1:18081 \
  your-dsm-user@your-nas.local
```

Open `http://127.0.0.1:18080/` and `http://127.0.0.1:18081/` on the Mac running that command. Enter each account's password and approve two-factor authentication on its trusted device. The password and verification code go into that page, and the session is saved to the account's private bind mount.

## DSM Says `administratively prohibited`

DSM's SSH server initially rejected the tunnel with `administratively prohibited`. An ordinary SSH connection worked because it uses a different permission.

On my NAS, a standalone drop-in didn't produce the effective settings I needed, and neither did an attempted Include. The working configuration was this block in `/etc/ssh/sshd_config`, after the existing user-specific blocks. The global forwarding policy stayed in place.

```text
Match User your-dsm-user
    AllowTcpForwarding local
    PermitOpen 127.0.0.1:18080 127.0.0.1:18081
```

An SSH change on a NAS is a good way to lock yourself out of it, so apply this one in order:

1. Keep the current session open.
2. Back up the configuration.
3. Add the `Match` block.
4. Validate it with `sudo /bin/sshd -t`.
5. Check the effective policy with `sudo /bin/sshd -T -C "user=your-dsm-user,host=CLIENT_IP,addr=CLIENT_IP"`. Substitute the SSH client's IP.
6. Reload. My command was `sudo systemctl reload sshd.service`.
7. Start a fresh tunnel.

Once both accounts are downloading, close the tunnel. You can remove the forwarding exception and re-enable it when Apple next needs an interactive sign-in.

## Locked for Security Reasons

One account went straight through.

Apple reported that the second account had been **locked for security reasons** (`-20209`), then returned a generic credential rejection (`-20101`). I started that container with a fresh session directory, which established that the problem persisted outside its old session. A private-browser sign-in on Apple's own site also failed. The recovery page then briefly returned `503`.

After recovery through iForgot, Apple accepted the password in a fresh browser session and sent a two-factor prompt to the trusted phone. The second container then authenticated and began downloading. Apple publishes [locked-account guidance](https://support.apple.com/en-us/102640).

The part worth keeping: a passkey working on an already trusted phone didn't establish that a fresh password sign-in worked.

The account also needs **Access iCloud Data on the Web** for this approach. If **Advanced Data Protection** is enabled, icloudpd can request temporary web access, but the approval expires and requires interaction again. Check that constraint before relying on the setup for unattended backups. Apple can also expire a regular session and ask for another sign-in. See the [icloudpd authentication documentation](https://icloud-photos-downloader.github.io/icloud_photos_downloader/authentication.html).

## A Running Container Is Not a Working Backup

Both containers use `restart: unless-stopped`, a [Docker restart policy](https://docs.docker.com/engine/containers/start-containers-automatically/), so they should come back when Container Manager starts after a normal NAS reboot. I verified the restart policy on the NAS. I didn't reboot the NAS to test it. The session directories and photo folders live on the NAS outside the containers.

A running container can still be waiting for an Apple password or 2FA code, so container uptime alone is an incomplete check.

I added a DSM Task Scheduler check for both containers. It reports a stopped container, an Apple sign-in prompt in recent logs, or three hours without a successful check or download progress. The script uses the example projects `icloudpd-one` and `icloudpd-two`. If you chose other project names, update the labels in the loop and check the generated container names with `docker compose ps`. The Docker path is the example for DSM Container Manager. Update it if your installation uses a different path.

```sh
#!/bin/sh
# Run on the NAS. Nonzero status lets DSM Task Scheduler mail the result.
# Update this path if your Docker CLI is installed elsewhere.
docker=/var/packages/ContainerManager/target/usr/bin/docker
failed=0

for account in one two; do
    container="icloudpd-$account-icloudpd-1"
    state=$("$docker" inspect --format '{{.State.Status}}' "$container" 2>/dev/null) || state=unavailable
    if [ "$state" != running ]; then
        printf '%s iCloud backup: container status is %s. Check Container Manager.\n' "$account" "$state"
        failed=1
        continue
    fi

    if logs=$("$docker" logs --since 3h "$container" 2>&1); then
        diagnosis=$(printf '%s\n' "$logs" | awk '
        /Waiting for .*password|Waiting for .*code|[Ii]nvalid email\/password|[Tt]wo-factor authentication.*expired/ { auth=1 }
        /INFO[[:space:]]+Downloaded |INFO[[:space:]]+All .* have been downloaded|INFO[[:space:]]+No .* to download/ { auth=0; healthy=1 }
        /ERROR.*Error processing user/ { healthy=0 }
        END {
            if (auth) print "Apple sign-in or verification is required."
            else if (!healthy) print "No successful scan or download progress in the past three hours. Check Container Manager logs."
        }
        ')
    else
        diagnosis="Unable to read backup logs."
    fi
    if [ -n "$diagnosis" ]; then
        printf '%s iCloud backup: %s\n' "$account" "$diagnosis"
        failed=1
    fi
done

exit "$failed"
```

In **Control Panel → Task Scheduler**, create a scheduled **User-defined script** task as **root**, as described in [Synology's Task Scheduler help](https://kb.synology.com/en-af/DSM/help/DSM/AdminCenter/system_taskscheduler?version=7). Paste the script into the task and set it to run every 30 minutes from **00:00 through 23:30**. Select **Send run details by email** and **Send run details only when the script terminates abnormally**, and enter your alert address.

I initially set the last run to **00:30**. That produced a half-hourly check that ran twice a day and took the other twenty-three and a half hours off.

## The Email That Didn't Send

The mail setup had a wrinkle. I already received some DSM notifications, yet the test task ran without an email. Signing in to Gmail in [DSM's email settings](https://kb.synology.com/en-uk/DSM/help/DSM/AdminCenter/system_notification_email) got the Task Scheduler email working on my unit.

If yours still fails, check the selected provider and use DSM's **Send a test email**. Synology also documents Custom SMTP for Task Scheduler email with Gmail. Then test the task itself with `echo "iCloud backup alert test"; exit 1` in a separate task. That verifies delivery without stopping either backup. Disable the test task after the message arrives.

## When the Files Are There but Synology Photos Looks Empty

The iCloud files were visible in File Station under `/home/Photos/iCloud Archive`, while only the phone uploads showed up in Synology Photos. The fix was inside **Synology Photos → Account icon → Settings → Personal → Indexing → Re-index**.

The `/photo` directory shown elsewhere in DSM is for Shared Space. The iCloud archive belongs under `/home/Photos` for Personal Space. Once the re-index finishes, search Synology Photos for a known filename from the archive. Older imports can appear far back in the timeline under their capture dates, which looks a lot like not appearing at all. See Synology's [missing-photos troubleshooting guide](https://kb.synology.com/en-sg/DSM/tutorial/What_can_I_do_if_photos_doesnt_show_items).

## What I Actually Verified

Both accounts authenticated and began writing completed files into their own NAS folders. I received the scheduler test email and read back the enabled half-hour schedule through 23:30. The initial imports were still underway when I verified downloads. I later confirmed that the archive appeared in Synology Photos after re-indexing Personal Space.

Once the initial imports finish, open older originals and videos from each archive in Synology Photos. Then take a new photo on each account and confirm it arrives without a manual run. Repeat that last check after the next NAS reboot or DSM update.

A post-deployment reboot was not part of this test.

---

Employers thinking *I want someone who writes down which reboot he didn't test*: [I'm on LinkedIn](https://www.linkedin.com/in/andrewrich/) and [reachable by email](mailto:andrew@projectinsomnia.com). I'm a Principal SRE by trade, and a backup I haven't watched fail is one I don't trust yet.

Maybe you own a business and you're thinking *I have a NAS in a closet and no idea what it backs up*. That's what [Night Owl Studio](https://nightowlstudio.us/) is for. The BeeStation at the top of this post was a Night Owl job. Automation, set up by someone who checks that the alert email arrives before he needs it.
