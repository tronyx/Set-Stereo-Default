# 📜 Changelog

The notable changes to set_stereo_default, newest first.

The project doesn't use version numbers. Each entry is one merge into `master`, which always has the latest release, and links to its pull request for the full details. Changes waiting on `develop` are listed under **Unreleased**.

## Unreleased

Nothing yet.

## 2026-12-14 · [#42](https://github.com/tronyx/Set-Stereo-Default/pull/42)

### Changed

- The Docker image now uses Alpine 3.25 (before, 3.24). With it come ffmpeg 9.1 (before, 8.1.4) and MKVToolNix 104.0 (before, 99.0). Python stays at 3.14. All the tests pass with these versions.

## 2026-12-10 · [#40](https://github.com/tronyx/Set-Stereo-Default/pull/40)

### Project

- When the midweek scan finds a high or critical vulnerability that has a fix in a published image, it now starts a new build of that image. Before, the fix waited for the Monday build. As on Mondays, `develop` is built first, and `latest` only after `develop` passes all the tests. See [Docker](docs/docker.md).
- The Windows real-file tests now unpack ffmpeg with Windows' own `tar`. The newest Windows runner image no longer has `unzip`, so the job failed before it ran any tests.

## 2026-12-03 · [#39](https://github.com/tronyx/Set-Stereo-Default/pull/39)

### Added

- The Docker images now have an SBOM (software bill of materials), a list of all the packages in the image and their versions. They also have a provenance attestation, a record of how the image was built. Both are stored in the registry with each image, for `amd64` and for `arm64`. Before the build finishes, it makes sure that both registries have them. See [Docker](docs/docker.md).

## 2026-11-20 · [#36](https://github.com/tronyx/Set-Stereo-Default/pull/36)

### Project

- The scans of the Docker images now use Trivy 0.76.2. The image of Trivy 0.76.1 has known vulnerabilities in `musl`, in `libcurl` (24 CVEs, one of them high), and in two Go modules. Trivy 0.76.2 fixes them.

## 2026-11-14 · [#35](https://github.com/tronyx/Set-Stereo-Default/pull/35)

### Added

- `--sub-charset CHARSET` converts MKV text subtitles that are not valid UTF-8 to UTF-8, for example `--sub-charset windows-1252`. When mkvmerge reports such a subtitle track, the script remuxes the file again and converts only that track. A track that is already UTF-8 stays as it is. At the end of the run, the script lists the files that it converted, so that you can make sure that the characters are correct. If mkvmerge does not know the character set, the script does not change the file. See [Troubleshooting](docs/troubleshooting.md).

### Fixed

- The script no longer damages MKV subtitles that are not valid UTF-8. Some older files have text subtitles in another character set, for example Windows-1252. mkvmerge 59 and newer replace each of these characters with "�" when they remux the file. Before, the script used this new file and only showed the warning of mkvmerge. Now it does not change the file, names the subtitle track, and lists the file at the end of the run. See [Troubleshooting](docs/troubleshooting.md) for how to convert the subtitles. With mkvmerge 58 and older, which copy the characters without a change, nothing changes. The script now also tells mkvmerge to show its messages in English, so that the script can recognize this warning on every system.

### Project

- The real-file CI jobs that download ffmpeg or MKVToolNix now try each download again, up to five times. On 2026-11-09, GitHub answered both ffmpeg downloads with an HTTP 504 error for a short time, and both jobs stopped before any test ran. The static-build job also saves the ffmpeg archive to a file before it unpacks it. Then a download that starts again can't break the archive. The jobs also use the new name of the ffmpeg builds' repository, `FFmpeg-Builds/FFmpeg-Builds`. The old name, `BtbN/FFmpeg-Builds`, works only through a redirect from GitHub.

## 2026-11-02 · [#34](https://github.com/tronyx/Set-Stereo-Default/pull/34)

### Fixed

- A stop sometimes left a temporary folder next to an MKV file. Ctrl+C or SIGTERM sometimes arrived just as the script started mkvmerge. Then mkvmerge kept running after the script stopped. It made the temporary folder again and wrote a complete new file in it, and the next run reported the folder as a leftover. ffmpeg and ffprobe also kept running in this case, but they left no files. Now the script also stops a tool that starts at the moment of the stop. The original file always stayed as it was. The random stop tests on Windows found the problem. A new test makes sure that the script stops the tool.

## 2026-10-22 · [#31](https://github.com/tronyx/Set-Stereo-Default/pull/31)

### Project

- The scans of the Docker images now use Trivy 0.76.1. Trivy downloads its list of known vulnerabilities over an encrypted connection. Version 0.76.1 no longer trusts the certificates of the eMudhra intermediate certificate authority (CA), whose keys were compromised.

## 2026-10-18 · [#30](https://github.com/tronyx/Set-Stereo-Default/pull/30)

### Project

- The tests that stop the script at random moments now also run on Windows. There, they press Ctrl+C in a hidden console of the script's own, as a person at the keyboard does, with Python 3.10 on GitHub. Before, these tests ran only on Linux and macOS. Against the script before #28, 18 of 100 random stops on Windows failed, with files counted as `Error`.
- A test of a stop with `--jobs` sometimes failed on a slow machine. It expected the script to note the stop within 0.1 seconds, and on a busy macOS runner on GitHub this took longer. Now the test waits for the stop instead of for a fixed time. The script did not change.

## 2026-10-18 · [#29](https://github.com/tronyx/Set-Stereo-Default/pull/29)

### Fixed

- With `--jobs`, a stop sometimes counted a file as `Error`, with the message `ffprobe failed`. The list at the end then showed the file as a file that the script did not fix. Ctrl+C in a terminal, or a stop for the whole process group, also reaches ffprobe, ffmpeg, and mkvmerge, and they stop at once. The script noticed the stop a moment later. In that moment, a file whose tool had stopped looked like a failure. Now the script waits up to half a second for a stop after a tool fails, and it counts the file as `Cancelled`. The file always stayed as it was. The random stop tests on GitHub found the problem. New tests make sure that the script does this.

### Project

- A new real-file test on Windows sends Ctrl+C to a run with `--jobs 3` in a console of its own, as a person at the keyboard does. Each file in progress must count as `Cancelled` and stay as it was. On GitHub, the script runs with Python 3.10 in this test, because only Python 3.13 and older can show the problem that #28 fixed. Before, only a check outside the test suite did this.
- The license badge in the README sometimes showed "invalid" on a gray background. shields.io asked GitHub for the license each time, showed this when the request failed, and then kept the failed badge for 4 hours. Now the badge is static, so it always shows MIT.
- New tests cover six error paths of the script that no test reached before. Examples are a leftover that the script cannot delete, and a stop while the script takes the run lock. The test of a lock that cannot be used now makes the lock call of the system fail, instead of replacing the function of the script that locks.
- GitHub now combines the coverage that the logic tests measure on Linux, macOS, and Windows. So code that runs on only one system counts where it runs, for example the handler for Ctrl+C on Windows. The coverage badge shows the combined total. Before, it showed the coverage on Linux only, which went from 99% to 98% with the code that #28 added.

## 2026-10-17 · [#28](https://github.com/tronyx/Set-Stereo-Default/pull/28)

### Added

- `--delete-leftovers` deletes the temporary files and folders that an interrupted run left behind. With `--dry-run`, it only lists them. The script deletes a leftover only if nothing in it changed in the last hour, because another run can still use a newer one. It keeps a temporary folder that holds anything other than one file, and a leftover that is a symlink, and shows the reason. Files that Finder or Explorer make in a folder do not count. A folder is a leftover only if it has the exact name that the script makes. The script searches a folder with a name that only starts the same way, for example a renamed temporary folder. It shows a warning for that folder and lists it at the end of the run. The summary shows how many leftovers the script deleted, also with `--log-file`, which writes the line for each leftover only to the file. If a stop or a quit comes before the script changes videos, the message now says that no video files were changed, because leftovers can already be gone. Before, you had to delete leftovers yourself. New tests make sure that the script does these things.
- Only one run of the script at a time can work. Before the search, the script locks the file `.set_stereo_default.lock` next to itself, and in the Docker image in the mounted `/videos` folder. If another run holds the lock, the script stops at once with the new exit code `75` and does not change files. So a nightly run from cron cannot overlap the run of the previous night, also in a new Docker container. The operating system releases the lock when a run ends, also after `kill -9`, so a lock never stays behind. All users can read the lock file, also with a strict umask such as `077`, so a run as another user can lock it too. A dry run does not take the lock, but it shows a note if another run works. If the lock cannot be used, the script shows a warning and continues. New tests make sure that the script does these things.

### Fixed

- After a power failure or a crash, a file that the script changed shortly before was possibly empty or full of zeros. ffmpeg and mkvmerge leave the new file in the cache of the operating system (memory that holds data before it goes to the disk). The script then replaced the original with the new file immediately. On some file systems, for example XFS, the replacement can reach the disk before the data of the new file does. Now the script writes the new file to the disk before it replaces the original. It does the same for a backup that is a full copy. If the disk cannot write the data, the script keeps the original, deletes the new file, and reports the file as an error. New tests make sure that each file is on the disk before the script renames it. They also make sure that a failed write leaves the original as it was.
- On Windows, the script did not fix a read-only file (a file with a marker that blocks changes), and it left files behind. It remuxed the file, but it was not able to replace the original. Then it was not able to delete its new file or the backup, because these were also read-only. The script showed "unexpected error", and the next run said that the name of the file was possibly too long. Now the script reports a read-only file before it remuxes the file, also in a dry run. The message tells you how to remove the read-only attribute. The list at the end of the run shows the file with the files that another program has open. The script also deletes a read-only temp file that an earlier run left behind. New tests make sure that the script does these things, also with real files on Windows.
- With `--jobs`, Ctrl+C or SIGTERM did not stop the work on a file whose remux was already finished. The script then replaced the original after the stop, but the partial summary counted the file as `Cancelled`. A backup that was a full copy also continued to the end, which can take minutes. By default, `docker stop` waits 10 seconds, so it then killed the script, and temporary files stayed. A second Ctrl+C during the stop printed the summary while files were still changing. The script now stops the work on each file at the next safe point, and the file stays as it was. A safe point comes before the script writes the new file to the disk and before the replacement. A backup copy also stops after the current 1 MB part. The script ignores a second Ctrl+C or SIGTERM until it stops. The partial summary counts each file by what happened to it, also a file that finished while the script stopped. New tests make sure that the script does these things.
- With `--backup`, a stop (Ctrl+C or SIGTERM) at one exact moment left a backup next to a file that the script did not change. This moment was just after the script made the backup, before it started to replace the file. The backup suggested that the file changed, and the next run with `--backup` made one more numbered backup. Now the script also removes the backup in this case. If a stop comes before the script replaces an older `<name>.bak`, the script keeps that older backup. New tests make sure that a stop at any line of the replacement leaves no backup next to an unchanged file.
- On Windows, the commands that `--dry-run` shows did not paste correctly into Command Prompt or PowerShell. The script quoted them for the shells of Linux and macOS. Command Prompt split each path with a space, and PowerShell split each name with an apostrophe. Now, on Windows, the script puts double quotes around each part of the command that needs them. Command Prompt and PowerShell both read these quotes correctly. The test of the dry-run command now makes sure that the tool gets the same arguments as in the real run, also on Windows.
- A file name, or the metadata of a track such as its language tag, can contain control characters. Control characters give commands to the terminal. The script showed these characters as they were, on the console and in the log file. So a downloaded file was able to clear the screen, or hide or change lines of the output. Now the script shows each control character as an escape, for example `\x1b`, so the character does not act. A line break in a file name on Linux or macOS still starts a new line. New tests make sure that the console, the log file, and the progress bar show the escapes.
- A user who can write to your media folder was able to make the script write a file to another place. The script wrote each new file next to the original, with a name that was easy to predict. A symlink with that name made ffmpeg or mkvmerge write through it, for example as root to a file of the system. Now the script writes each new file in a new private folder next to the original. On Linux and macOS, only the user that runs the script can open this folder. A weaker trick is still possible, and the docs tell you how to avoid it. The new file now also has the name of the original. So a file with a name of 255 characters, the limit of most file systems, can now be fixed. Before, the script reported that the name was too long. New tests make sure that the script does these things.
- On Windows with `--jobs`, Ctrl+C counted the files in progress as `Error`. The list at the end also showed some of them as files that the script did not fix. Windows sends Ctrl+C to ffmpeg and mkvmerge too, so their remuxes stopped at once. With Python 3.10 to 3.13, the script noticed the stop only after one of these files was done. So the script took each stopped remux for a failed one. The files stayed as they were, and no temporary files stayed. Now the script notes Ctrl+C the moment that it arrives, and it counts these files as `Cancelled`. New tests make sure that the script does this. A test with a real Ctrl+C on Windows found the problem with Python 3.11, and showed that the fix works with Python 3.11 and 3.15.
- On a share or a drive that a Mac used, the script took the `._` file next to each video for a video, for example `._Movie.mkv`. macOS writes these files on SMB shares and exFAT drives, and they hold only data for Finder. ffprobe failed on each one. So each run counted one error for each video, listed these files as files that it did not fix, and ended with exit code `1`. Now the search skips these files and writes a line about each one. New tests make sure that the script does this.

### Project

- A property test sometimes failed the health check of Hypothesis, because it filtered out most of the track lists that it drew. Now it builds only lists with one default track, so it checks the same thing without the filter.

## 2026-10-14 · [#27](https://github.com/tronyx/Set-Stereo-Default/pull/27)

### Project

- The property test that makes a remux lose one thing at a time describes each kind of loss as one entry in a table, saying when it applies and how to make it, instead of two long chains of conditions, which CodeFactor flagged as too complex. It checks the same things and draws the same examples as before.

## 2026-10-12 · [#26](https://github.com/tronyx/Set-Stereo-Default/pull/26)

### Fixed

- The script could not fix an MP4, M4V, or MOV file that has chapters but lost its chapter track. Some web downloads are like this, and ffprobe shows "Referenced QT chapter track not found" for them. ffmpeg writes a new chapter track from the list of chapters, so the new file had one stream more than the original. The post-remux test then rejected it with "stream count changed". Now the new file can gain a chapter track when the original has none, which also repairs the file. A new test makes such a file and runs the script on it.

## 2026-10-11 · [#25](https://github.com/tronyx/Set-Stereo-Default/pull/25)

### Project

- The README and the How it works page now explain why the script writes a new file, and does not edit the file in place with a tool such as mkvpropedit. The page about seeding also says more exactly which torrents fail: a torrent that seeds from the path that the script changed. A torrent that seeds from another path, which is a hard link to the original, continues to work.

## 2026-10-11 · [#24](https://github.com/tronyx/Set-Stereo-Default/pull/24)

### Changed

- In MP4, M4V, and MOV files, the script now shows a warning when ffmpeg gives the default flag to a subtitle or video track. If no subtitle track in a file has the default flag, ffmpeg gives it to the first subtitle track, and nothing can prevent this. Before, the script did not tell you. Some players start subtitles automatically when a subtitle track has the default flag, so the warning names each file in which subtitles can now appear. The troubleshooting page tells you how to remove the flag with MP4Box. Tests with ffmpeg 4.4 to 9.0 show this behavior, and a new test makes such a file and runs the script on it.
- At the end of the run, the script now lists each file that got a warning, before the list of files that it did not fix. Each file has a short note about its warning, under a heading that tells you what the warning means. The list includes files in which ffmpeg gave a subtitle track the default flag, files that lost flags that ffmpeg cannot write, files for which mkvmerge showed warnings, and leftover temp files that the script skipped. Before, these warnings scrolled away in a long run.

## 2026-10-10 · [#23](https://github.com/tronyx/Set-Stereo-Default/pull/23)

### Fixed

- With mkvmerge 57 or older, the script changed more than the audio default flags in some MKV files. If two subtitle tracks had the default flag, mkvmerge removed it from the second track. The post-remux test compared all flags except the default flag, so it did not find this change. Now, in MKV and WebM files, the post-remux test also compares the default flag of each subtitle and video track. With mkvmerge 57 or older, the script rejects such a remux, does not change the file, and tells you to update MKVToolNix to 58 or newer. The docs now recommend MKVToolNix 58 or newer instead of 54. The random-layout tests found the problem with mkvmerge 45. A new test runs the script on a file with two default subtitle tracks.
- Sometimes a stop (Ctrl+C or SIGTERM) during a remux made the partial summary count the file as an error, although the line of the file said "cancelled". The file was not changed, and the script removed its temp file. This occurred when Python dropped the exception that the stop raised, so the run continued with the result of the killed remux. Now the script counts such a file as cancelled. The random-stop tests found the problem on macOS.

### Project

- The README and the pages in [`docs/`](docs/README.md) are rewritten in plain English, in the style of ASD-STE100 Simplified Technical English. The sentences are short and active, with no contractions. Each special term, for example remux or hard link, has a short definition at its first use. The bold labels on the Docker, troubleshooting, and testing pages are now headings, so GitHub shows a table of contents for these pages. On the troubleshooting page, each heading is the exact message from the script. The facts, the commands, the quoted messages, and the links did not change, and each heading that a link points to kept its anchor.

## 2026-10-10 · [#22](https://github.com/tronyx/Set-Stereo-Default/pull/22)

### Fixed

- Ctrl+C or SIGTERM landing just after a file's remux had finished, before it was checked, left the finished remux behind as a temp file (`<name>.tmp_remux.<ext>`), although the run said the temp files had been removed. The original was untouched, and the next run reported the temp file as a leftover, safe to delete. It's now removed wherever a stop lands. Found by the random-stop tests; a new test stops a run at every line from writing a remux to swapping it in, and checks that no temp file is left.

### Project

- A [security policy](.github/SECURITY.md) says how to report a vulnerability: privately, through GitHub's "Report a vulnerability" form, not in a public issue. It covers which versions are supported (the latest release), what's in scope for a script that changes files across a media library and sometimes runs as root, and what to expect in reply. The issue page, the bug report form, the contributing guide and the README point to it.

## 2026-10-10 · [#21](https://github.com/tronyx/Set-Stereo-Default/pull/21)

### Project

- The README is down from about 6,500 words to 1,400: what the script does, a quick start with Docker and with Python, the six most common options, and what to know before a first run over a whole library (hard links and seeding break, and the disk space it needs). Everything else moved, as it was, to pages in [`docs/`](docs/README.md): installation, usage with every option, Docker, how the script works, troubleshooting, and how it's tested. The README links to each page. `--help`, the bug report form and the issue page's "Read the guide" link point to the docs too. The README's badges now show tests and coverage for `master` only.
- A new test checks that every link in the README, the docs, the changelog and the files in `.github` leads somewhere: to a file that exists and, for a link to a heading, to a heading that's there, worked out the way GitHub makes a heading's anchor (checked against the anchors on this project's own page). Links to this repository's files on GitHub, as in the issue forms and `--help`, are checked against the files here too. So moving or renaming a page, or rewording a heading, can't quietly break the links to it. It runs with the logic tests, on every platform and in the Docker image, and needs nothing extra.
- The README is now the image's description on Docker Hub, which had none, with a one-line summary for search results. A new workflow publishes it whenever a release changes it, with its links to the docs made absolute so they work there too. It uses a Docker Hub token of its own, since updating a description needs Delete access, which the token the image jobs use doesn't have.
- The docs are also in the repository's wiki, copied from `docs/` with each release that changes them, so the wiki describes the released script. Only link targets change on the way: links between pages lose their `.md`, the docs index becomes the wiki's Home page, and links out of `docs/` point at the files on GitHub. Every other byte is copied as it is, so alerts and tables come through exactly. A footer on every page says the wiki is a copy. It uses no third-party action, just Python and git, since the job can write to the repository, and the docs tests check that every link in the wiki copy leads somewhere too.

## 2026-10-08 · [#18](https://github.com/tronyx/Set-Stereo-Default/pull/18)

### Changed

- Every file that couldn't be fixed is now listed at the end of the run, just before the summary, not only damaged ones: a file another program had open, one that was changed during the run, and any other failure too, each with its full path. They're grouped by what to do about them, each group under a heading that says so (replace it, close the program that has it open, or run the script again), and anything without a fix of its own comes last, pointing back to the line about it. A stopped run lists the ones it found, but not the files the stop itself interrupted.

### Fixed

- mkvmerge's warnings about different tracks were shown as one, since warnings that differed only in their numbers counted as one kind: `gap in track 1 (and 2 more like it)` hid that tracks 2 and 3 had gaps too. A track number now counts, so each track's warning is shown; byte positions and other numbers still collapse as before. And mkvmerge's warnings are no longer lost when its output turns out not to be a regular file (something put a link at its temp name); they're shown just before that error, as they are before any other.

### Project

- The README's Troubleshooting entry for a damaged file covers the rare file that plays to the end anyway: its header just overstates its length, and remuxing it once yourself (e.g. with mkvmerge) gives it a correct one, so the script can then fix it.

## 2026-10-08 · [#17](https://github.com/tronyx/Set-Stereo-Default/pull/17)

### Changed

- A damaged file, usually an incomplete download, is now reported in plain words: `only 9:41 of this 41:52 video could be read, so the file seems to be damaged or an incomplete download. It was left as it is; replace it (e.g. search for it again in Sonarr or Radarr), then run the script again.` It used to read `post-remux check failed (duration dropped from 2512.0s to 581.6s; the original may be incomplete), keeping original untouched`, which didn't say what to do. This is checked before anything else about the remux, since a damaged file explains whatever else is wrong with it. The file is still left untouched and counted as an `Error`. A new real-file test covers an incomplete download that's the right size with zeros where its end should be, as some download clients leave it.
- Damaged files are also listed at the end of the run, with their full paths, just before the summary, saying what to do about them. In a run over a whole library, the line about each one has long scrolled away by then, and the summary only counts them as errors. The list is sorted, so a show's episodes are together, and a stopped run lists the ones it found too.
- mkvmerge's warnings are no longer shown for a damaged file. For an MKV like the one above, they were a line of byte positions (`Error in the Matroska file structure at position …`, then `Still resyncing at position …` again and again) saying in mkvmerge's terms what the plain message now says. For any other file they're still shown, now once the file has been checked rather than before: just before the reason a file was left alone, where they may help explain it.
- mkvmerge's warnings show each kind once, with a count, instead of one line per byte position: `Still resyncing at position 511838020 (and 14 more like it)`. Warnings that differ only in their numbers count as one kind, and the others come through as they are. A short glitch mkvmerge recovers from in the middle of an MKV, which leaves the file fixable, could otherwise fill the warning with a dozen such lines.

### Fixed

- With `--log-file`, warnings and errors about a file reached the console without the `[i/N] path` line that says which file they're about, so they named the file but not its folder, and with `--jobs` there was no telling which file a line belonged to. That line is printed above a file's first line in the log file, usually its decision, which the console doesn't show with `--log-file`, and wasn't printed again for the console. The console and the log file now each get it above the first of a file's lines they show.

## 2026-10-07 · [#16](https://github.com/tronyx/Set-Stereo-Default/pull/16)

### Project

- After each release, a new workflow moves `develop` up to `master`'s merge commit (a fast-forward, with no new commit), so the two branches stay level and GitHub no longer offers to merge `master` back into `develop`. If `develop` can't be fast-forwarded, the run fails and says so.

## 2026-10-07 · [#15](https://github.com/tronyx/Set-Stereo-Default/pull/15)

### Fixed

- The Docker image only got Alpine's security fixes for the packages it adds (ffmpeg, MKVToolNix, Python), not for the ones the `alpine` base image itself comes with, such as zlib, musl and OpenSSL: those waited for Alpine to publish a new base image, however often the image was rebuilt. Each build now upgrades them too. Trivy's first scan found one such fix waiting, in zlib.
- With `--backup --existing-backups replace`, a run stopped just after making a file's backup, then run again, left a stray `<name>.bak.tmp_remux.<ext>` next to the file, which later runs reported as a leftover temp file. The stopped run's `.bak` was a hard link to the untouched file, and renaming the new backup over another link to the same file does nothing, but succeeds. The new backup's temp name is now always removed. The backup itself was always a true copy of the original. Found by the random-stop tests on macOS.

### Project

- ruff also checks pycodestyle's rules now, including its whitespace checks, which need ruff's preview mode, and a line length of 120. A missing space around `=` had slipped into the property tests unnoticed. Preview mode's other rules found a few small things, now fixed: docstrings that show a backslash are raw strings, and `file_context()` is typed as the generator it is.
- The weekly run is ready for `develop` as the default branch, where GitHub runs it: it tests and rebuilds `develop`, and once every job has passed, starts the same run on `master`, which rebuilds `latest`. So both Docker images get Alpine's security fixes every week, `develop` first, and nothing is ever pushed to `master`.
- Each Docker image is now scanned with Trivy before it's published, on each architecture. Every known vulnerability with a fix is listed in the run's log and, except for pull requests, in the repository's Security tab; a critical one fails the run, so that image isn't published. Trivy is pinned by digest, like actionlint, and a Trivy outage only skips the scan.
- The published `develop` and `latest` images are scanned with Trivy again every Thursday, midway between the Monday rebuilds, on both architectures, so a vulnerability found after an image was built shows up in the Security tab without waiting for its next rebuild; a fixable critical one fails the run, which emails the maintainer.
- Dependabot checks for a new Alpine release weekly instead of monthly, since a security fix that's only in a new release can't reach the image through the weekly rebuild.

## 2026-10-07 · [#14](https://github.com/tronyx/Set-Stereo-Default/pull/14)

### Fixed

- MP4, M4V and MOV files with chapters often couldn't be fixed. ffmpeg writes a new chapter track from the file's chapters on every remux, and the script copied the original's too. In an MP4 whose video has B-frames and whose audio is AAC, as most web releases' do, the copy came through as an extra data stream, so the remux was rejected with `post-remux check failed (stream count changed from 5 to 6)`; in any M4V or MOV, ffmpeg refused it (`ffmpeg remux failed: ... Tag text incompatible with output codec id`). The original's chapter track is now left out, and the post-remux check takes the new one in its place, as long as there's still exactly one. The files were left untouched before, so nothing was lost; run the script again to fix them. A new real-file test remuxes each of the three with chapters, B-frames and AAC.

### Project

- The random tests now cover chapters too. The property tests give MP4, M4V and MOV files a chapter track anywhere after the video, check that a remux with ffmpeg's new one in its place passes and that one gone, copied twice or changed into another stream is rejected, and check that ffmpeg's command leaves out exactly the chapter tracks. The random real-file layouts are now made in M4V and MOV as well as MKV and MP4, are 2 seconds long, and sometimes have chapters, B-frames, or only AAC audio; run against the script from before the fix, they find both ways it failed.

## 2026-10-06 · [#13](https://github.com/tronyx/Set-Stereo-Default/pull/13)

### Fixed

- Ctrl+C or SIGTERM arriving once every file was done, while the summary was being printed, or in the moment between the search and the first file, ended the run with a Python traceback instead of the summary. A stop is now ignored once the files are done, since only the summary is left, and one that lands anywhere else in the run is reported like any other stop. The script also puts back the signal handlers it found when it returns, for programs that call it from Python.
- A stop that arrived while Python was inside a finalizer (a finished tool's process object being collected, which can happen between any two steps) was lost: Python drops an exception raised there, so the run carried on, quietly cancelled the files that hadn't started, and ended with exit code 0 and a summary that didn't mention them, plus an `Exception ignored ... Stopped` traceback. The stop request is now checked after each phase of the run, so a lost one is still acted on, with the partial summary and exit code of any other stop, and the dropped exception is kept quiet. Found by the random-stop tests on macOS.
- On Windows, a file another program had open (a media player, or Plex, Jellyfin or Emby scanning it) couldn't be replaced by its remux, which was right, but it was reported as an `unexpected error` with a raw `[WinError 5]`, and with `--backup` a `.bak` of the untouched file was left behind. It's now reported as `couldn't swap the new file in (Access is denied), so it's left as it was -- is it read-only, or open in another program?`, and a backup made for a swap that didn't happen is removed again.
- A file whose name is at the file system's limit (255 characters), so the temp name doesn't fit, was reported as an `unexpected error` (`Filename too long`, or on Windows the puzzling `The filename, directory name, or volume label syntax is incorrect`). It's now reported as `can't use the temp name ...; the name may be too long for this file system`.
- A language tag with a space before its region separator (`en -US`) compared as `en` plus a trailing space rather than as English. The part before the separator is now trimmed too.
- After an `--avi-reorder`, a target whose language tag was `und` and whose remux reported a real language, or none, was rejected with `target audio track didn't end up first`. Languages are now compared there the way they are everywhere else: only when both are known.

### Project

- The real-file tests also try random track layouts, 30 per job on every push and 300 on the weekly run: an MKV or MP4 with up to four audio tracks of random channels, codecs, languages, names and flags, in random order, with or without subtitles and a font attachment. What the script does with each is checked against a separate restatement of the README's track-picking rules, and the file must come through with only the default flags changed, or byte for byte as it was. Each test's ID shows the seed, so `SSD_FUZZ_SEED=<seed>` replays a failure and `SSD_FUZZ_CASES=<count>` tries more.
- On Linux and macOS, the real-file tests also stop the script with Ctrl+C or SIGTERM at random moments of a run over six files, 10 times per job on every push and 100 on the weekly run: sent the way a terminal does (to the script and its remux alike) or the way `docker stop` and `kill` do (to the script alone), with a random `--jobs` and sometimes `--backup`. The script must exit with the signal's code and a partial summary, or with 0 if it had finished, never with a traceback; leave no temp file; leave every file either as it was or properly fixed, and every backup a copy of the original; and a second run must finish the job. This is what found the stop windows fixed above.
- The real-file tests also cover Windows' edges: a path longer than its 260-character limit (fixed, with long paths enabled), and a file another program holds open for reading or exclusively, with and without `--backup` (reported, left alone, the rest of the folder still fixed); and on every platform a name at the 255-character limit. These found the two messages fixed above.
- The real-file tests also try a folder the user can't write to and a file they can't read (run as a user who isn't root), and a 2 MB disk the remux doesn't fit on (in the Docker image, where the tests now run as `nobody`, like `docker run --user`, with a tmpfs standing in for the full disk): each is reported with the tool's own error, the file left as it was, no temp file left behind, and the full disk's space given back.
- Property-based tests with [Hypothesis](https://hypothesis.readthedocs.io) (`tests/test_properties.py`; a new entry in `requirements-dev.txt`, and skipped without it) try random inputs on the decisions that don't need real files: picking the track, the post-remux check, language tags, `--input-file` lines and the search for files, 150 examples per property on every push and 1,500 on the weekly run. They found the two language fixes above.
- The real-file tests also kill a run outright partway through a remux, with and without `--backup`: the whole process tree, as a reboot or the OOM killer would (Linux and macOS), or the script alone, as `kill -9` or Task Manager's End task does, leaving the remux to finish or die on its own. The original must be untouched, and the next run must report the leftover temp file, remux the original afresh rather than trust it, and leave nothing behind.
- The logic tests also run on the next Python's pre-release (3.15 for now), as a heads-up: that job may fail without failing the run.

## 2026-10-05 · [#12](https://github.com/tronyx/Set-Stereo-Default/pull/12)

### Changed

- A missing ffmpeg or ffprobe is reported before the search for files rather than after it, which on a large library or a network share could take minutes. mkvmerge is still checked only once the search shows there are MKV files to process.
- With `--backup`, the check for existing `.bak` files before the run lists each folder once instead of checking every file on its own, which on a network share was one round trip per file.

### Fixed

- A symlink that someone had put at a file's temp name (`<name>.tmp_remux.<ext>`), or at a backup's staging name, was written through by mkvmerge, ffmpeg or the backup copy, and the link was then renamed over the original or into `.bak`, so the video itself became a symlink to wherever the link pointed. Whatever has the temp name is now removed before the remux, a remux that isn't a regular file is never swapped in, and a backup copy only ever writes a new file.
- A file that another program replaced, edited or removed while it was being remuxed (e.g. Sonarr or Radarr importing an upgrade) was overwritten by the remux of the old version, silently losing the change. The script now checks that the file is unchanged before making its backup and again right before swapping the remux in (without hard links the backup is a full copy, which can take minutes on a share, so a change during it has to be caught too); if it changed, the file is left as it is now, any backup just made of the superseded version is removed, the file is reported as `changed by another program during the remux` and counted as an `Error`, and the next run fixes the new version.
- Run on a relative path such as `.`, files whose names start with `-` or `@`, or contain a colon (`Movie: Part 2.mp4`), failed with errors like `Missing argument for option` or `Protocol not found`, because ffprobe, ffmpeg and mkvmerge read the bare name as an option or a web address. Every path is now made absolute before it's used, so these files are fixed like any other. File headers show the full path as a result.
- With `--backup` on storage without hard links (exFAT, some network shares), where the backup is a full copy, a copy that failed partway (a full disk, a dropped share) left a partial `.bak` that looked complete, and with `--existing-backups replace` had already deleted the old one. Backups are now made under a temporary name and only renamed to `.bak` once complete, so a failed copy leaves the old backup, and the original, as they were.
- The list of files that couldn't keep their owner could overwrite another list made in the same second, and, when written to a shared temp folder by a run as root, follow a symlink someone had planted at its name and overwrite the file it pointed to. The list is now always created as a new file, never over or through anything already at that name, and its name includes the process ID (`set_stereo_default-owners-<date>-<time>-<process ID>.log`).
- On Linux, a file whose name isn't valid UTF-8 (old libraries can hold Latin-1 names) was fixed, but on most desktop locales each of its lines became a `--- Logging error ---` traceback on the console and was missing from `--log-file`. Such names are now written with the odd bytes as escapes, e.g. `caf\xe9.mkv`.
- `--log-file` naming a folder that doesn't exist ended in a Python traceback instead of an error message. It's now reported like any other invalid option, with exit code 2, as is a log file that can't be written for another reason, such as permissions.
- An MP4, MOV or AVI remux that lost a flag ffmpeg can't write (e.g. "commentary") and then failed a later check got both the `lost its ... flag` warning, which means the file was fixed, and the `post-remux check failed` error saying it was left untouched. The warning now only appears when the file really was fixed.

### Project

- The check before a remux replaces the original is split into one small function per rule, with no change in behavior, so it's easier to read and to change safely. Its complexity score went from E (36) to B (9).
- That check returns its result as one `Verification` value, the problem (if any) and the warnings to log if the remux is used, instead of filling in a list passed to it, so a caller can't lose the warnings by mistake. No change in behavior.
- Whether a file is an AVI reorder, and which stream is the target, are decided once and kept on the file's `Plan`, instead of being worked out again in each function that needs them. No change in behavior.
- The summary's counts are kept in a `Counter`, which reads as zero for an outcome that never happened, instead of a dictionary seeded with every outcome by hand. No change in behavior.
- mypy checks the script in strict mode, now that its last loose type hints (an untyped `dict`, and two lookups that returned a value of unknown type) are fixed. No change in behavior.
- Every third-party GitHub Action is pinned to a commit instead of a version tag, which its owner could move to other code, and the actionlint image to its digest. The Docker actions get the Docker Hub token and push the published image, so this keeps a compromised or moved tag from reaching either. Dependabot still proposes updates, moving each pin and its version comment together.
- The command-line options are passed around as one typed, read-only `Options` object instead of argparse's untyped one, with no change in behavior. mypy now checks every option the script reads, so a misspelled option name or a wrong type fails the checks instead of slipping through, and the backup setting no longer changes from yes/no to a mode partway through a run.
- `main()` can be called more than once in the same Python process. A second call used to print every line twice, report the first run's ownership problems again, and, after a stopped run, cancel every file. Each run now starts clean. It must be called from the main thread, which Python requires for installing the Ctrl+C and SIGTERM handlers, and one run at a time; its docstring says so.
- Removed an unused `position` setting from `process_file()` and `Progress`: nothing ever set it, so the file's progress bar was always on the top row, where it's now drawn directly.
- What happened to each file (`changed`, `unchanged`, `skipped`, `error`, `cancelled`) has its own `Outcome` type instead of being any string, so mypy rejects a misspelled one, which would otherwise have been counted somewhere the summary never shows.
- The README lists mkvmerge 45, the oldest version the tests run against, as the minimum instead of "any"; shows the lint and type-check commands next to the test command; and no longer says the coverage report misses the lines that run ffmpeg and mkvmerge, which the logic tests now reach.
- The README's dry-run sample shows the `--track-order` option mkvmerge is now given, and its Troubleshooting section explains `changed by another program during the remux`; `--help` lists that check under "Safe by default".

## 2026-10-04 · [#11](https://github.com/tronyx/Set-Stereo-Default/pull/11)

### Added

- **`--input-file FILE`** processes the paths listed in a file, one per line, in the list's order; `--input-file -` reads them from a pipe. Each line can be a plain path, a path quoted the way a shell or `ls` shows it (including `'\''` for an apostrophe and backslash-escaped spaces), a path relative to the list's folder, or one starting with `~`. Blank lines and `#` comments are skipped. In the Docker image, a list replaces the `/videos` default.

### Changed

- Paths are processed in the order you give them, each folder's files in alphabetical order, instead of every file from every path being sorted together. A file reached through more than one path is still processed once.

### Fixed

- MKV files with a subtitle between two audio tracks (common in some releases) were rejected with `post-remux check failed (stream#2 changed from subtitle subrip to audio ...)` and left unfixed. mkvmerge writes video, then audio, then subtitles unless told otherwise, so it moved the subtitle to the end. The script now tells it to keep every track where it was.

### Project

- The static-build and Windows CI jobs find the newest ffmpeg build however BtbN, which publishes those builds, names and releases them. A brief change there had stopped both jobs from finding one.

## 2026-10-04 · [#10](https://github.com/tronyx/Set-Stereo-Default/pull/10)

### Changed

- **In the Docker image, the path defaults to `/videos`**, where the image expects your videos to be mounted, so `docker run -v "/path/to/videos:/videos" tronyx/set-stereo-default --dry-run` is enough. Naming paths still works as before. With nothing at all after the image name, the image still shows the help, so a bare `docker run` never changes files. Outside Docker, a path is still required.
- In the Docker image, a forgotten `-v` now says `Nothing is mounted at /videos` and shows the `-v` to add.

## 2026-10-04 · [#9](https://github.com/tronyx/Set-Stereo-Default/pull/9)

### Added

- **A Docker image** with the script, ffmpeg, MKVToolNix and tqdm, for amd64 and arm64, built on Alpine (about 310 MB). It's published as `tronyx/set-stereo-default` on Docker Hub and as `ghcr.io/tronyx/set-stereo-default`: `latest` from `master`, rebuilt weekly for Alpine's security fixes, and `develop` from `develop`. The README's new 🐳 Docker section covers mounting folders, running as the files' owner, keeping the log and running on a schedule.

### Changed

- Progress bars are hidden automatically when the output isn't a terminal (cron, `docker run` without `-t`, `docker logs`, a pipe), instead of filling it with cursor codes. The same goes for the `Processing i/N...` counter shown with `--log-file`.
- `--help` shows how to run the script with the Docker image, which shows the help when it's given no options.
- In the Docker image, the ownership warning suggests `docker run --user` instead of `sudo`.
- A file with no audio says `SKIP (no audio streams found)`, like every other skipped file, so searching a log for `SKIP` finds them all.

### Fixed

- **The check before a remux replaces the original now compares every stream**, not just how many there are. A changed codec or channel count, a changed language or a lost track name rejects the remux, and the original is kept.
- **mkvmerge 52 and older drop four track flags** (commentary, audio description, hearing impaired and original language) when remuxing an MKV file. A remux that lost one is now rejected; update MKVToolNix to 54 or newer to fix those files.
- ffmpeg can't write those flags to MP4, MOV or AVI files at all, so a flag lost there is now reported as a warning. It used to go unnoticed.
- Recent mkvmerge versions (99 does; 82 and older don't) changed the MIME type of attached fonts from the older `application/x-truetype-font` to `font/ttf`, which ffmpeg, and players built on it, don't recognize as a font, so styled subtitles could lose their fonts. Font types now come through a remux unchanged.

### Project

- The real-file tests check that subtitles, chapters, track names and languages, font attachments and cover art all come through a remux unchanged.
- The real-file tests cover each common audio codec (AAC, E-AC3, DTS, TrueHD, FLAC and Opus, besides AC3) in MKV, and AAC, E-AC3 and Opus in MP4 and WebM.
- The logic tests cover the last untested paths, including running without tqdm, an unreadable ffprobe result, an unexpected error in one file, and `--ext` written with spaces, dots or capitals. Coverage is up from 96% to 99%.
- CI runs the logic and real-file tests on macOS too, with Homebrew's ffmpeg and MKVToolNix.
- CI tests mkvmerge 45, the oldest the README lists, from MKVToolNix's AppImage archive.
- CI builds the Docker image on every push, for amd64 and arm64 on their own runners, and runs all the tests inside it. It then runs the image as a regular user, as root (checking each file keeps its owner and permissions), and stopped with `docker stop` partway through a remux. The image that's published is that exact tested image, tagged once every test job has passed, never a separate rebuild.
- CI lints the workflow (actionlint, with shellcheck), the `Dockerfile` (hadolint) and the Markdown files (markdownlint).

## 2026-10-03 · [#8](https://github.com/tronyx/Set-Stereo-Default/pull/8)

### Project

- Issue forms for bug reports and feature requests. Blank issues are turned off, so every report asks for the details needed to look into it.
- Dependabot proposes updates to the GitHub Actions and to the pinned ruff and mypy once a month.
- This changelog.

## 2026-10-03 · [#7](https://github.com/tronyx/Set-Stereo-Default/pull/7)

### Changed

- **`--prefer-lang` is a preference, not a requirement.** A file with a stereo track in that language uses it. A file without one is handled as if the option wasn't given, instead of being skipped, and its line says so. Several stereo tracks in the preferred language still skip the file.

## 2026-10-02 · [#6](https://github.com/tronyx/Set-Stereo-Default/pull/6)

### Changed

- `--jobs` output prints as it happens. A file's `[i/N]` header is repeated when its lines follow another file's, and in a dry run each file's lines come out together.
- When remuxed files can't get their original owner (typically when running as root on an NFS share), there's one warning just before the summary. It gives the number of files, the owner they should have and the one they got, the `sudo -u <owner>` command to use instead, and a list file with every path.
- Summary labels are capitalized: `Changed: 5`, `Summary (Dry run, nothing was changed)`.
- One ffprobe run fewer per changed file, and about 9× fewer file-system calls when searching folders, which matters most on network shares.
- The script is marked executable, so it runs as `./set_stereo_default.py` on Linux and macOS.

### Fixed

- No ownership warning on storage that already gives files the right owner.
- Ctrl+C and SIGTERM also stop a running ffprobe or `mkvmerge -J`, so stopping with `--jobs` doesn't wait on a slow share.
- The `--avi-reorder` check matches languages however they're written, like everywhere else.

### Project

- The script was refactored with no change to its output, and has type hints throughout. CI runs ruff, and mypy for Linux and Windows.

## 2026-10-02 · [#5](https://github.com/tronyx/Set-Stereo-Default/pull/5)

### Fixed

- Unattended Windows runs (Task Scheduler, or input from `NUL`) no longer quit silently at the backup question. With no one to answer, new backups are numbered.
- A folder that can't be opened gets a warning, instead of its files being silently missing from the run.
- `--existing-backups` without `--backup` is an error instead of being ignored.
- The backup question says it only applies to files that get changed.

### Project

- The real-file tests also run on Windows in CI.

## 2026-10-02 · [#4](https://github.com/tronyx/Set-Stereo-Default/pull/4)

### Added

- `--existing-backups replace|number` answers the backup question up front.
- `--skip-symlinks` leaves symlinked files alone, and `--follow-symlinks` also searches symlinked subfolders.
- `--keep-dates` gives each changed file the original's dates.
- Language codes match however they're written (`en`/`eng`, `de`/`ger`/`deu`, `pt-BR`), in files and in `--prefer-lang`. A `--prefer-lang` value that isn't a language code is rejected.

### Changed

- **Python 3.10 or newer is required** (was 3.8).
- A dry run's summary says `would change`.
- `--help` has annotated examples, the exit codes and a link to the full guide.

### Fixed

- A remux that comes out more than 1% (and at least 1 second) shorter than the original is rejected, so truncated files are left alone instead of being "fixed".
- Symlinked files are fixed through their link, instead of the link being replaced by a separate copy.
- An existing `.bak` is never overwritten without asking.
- MKV files use mkvmerge's own track IDs, which can differ from ffprobe's. If the two tools disagree on the number of audio tracks, the file is left alone.
- Tool output is read as UTF-8 everywhere, so non-English track names on Windows are no longer garbled.
- Ctrl+C or SIGTERM while looking for files stops cleanly.
- A path that doesn't exist is reported instead of skipped silently.

### Project

- Coverage badges for `master` and `develop`, and the logic tests also run on Windows.
- New README sections for backups, symlinks, file dates and troubleshooting.

## 2026-10-02 · [#3](https://github.com/tronyx/Set-Stereo-Default/pull/3)

### Project

- A markdownlint config for the README's collapsible sections.

## 2026-10-01 · [#2](https://github.com/tronyx/Set-Stereo-Default/pull/2)

### Added

- Commentary and audio-description tracks are never picked, whether the file flags them or only their name says so.
- SIGTERM (`docker stop`, `kill`, systemd) stops cleanly like Ctrl+C, and exits with 143.

### Changed

- **The stereo track must be in the language that plays by default now**, so a stereo dub never replaces the original language.
- `--prefer-lang` became a language the stereo track must be in, not only a tie-breaker. (Relaxed again in [#7](https://github.com/tronyx/Set-Stereo-Default/pull/7).)
- **ffmpeg 4.4 or newer is the documented minimum.** Older versions can't read MKV commentary flags.
- With `--log-file`, warnings and errors still show on the console.

### Fixed

- Temp files are removed even if a stop arrives during the post-remux check, and a badly timed stop can no longer hang or leave a remux running.
- mkvmerge's "finished with warnings" exit code no longer counts as a failure.
- MKV files work with mkvmerge versions older than 65.
- ffmpeg error messages no longer fill up with progress output.

### Project

- End-to-end tests on real files generated with ffmpeg, run in CI against ffmpeg 4.4, 5.1, 6.1, 7.1 and the newest release, and weekly.
- The README was reworked, and the script documents itself in docstrings only.

## 2026-09-23 · [#1](https://github.com/tronyx/Set-Stereo-Default/pull/1)

### Added

- `--jobs N` remuxes several files at once.
- Ctrl+C stops cleanly: running remuxes are killed, temp files are removed, and the script exits with 130 and a partial summary.
- Each remuxed file is checked (no lost streams, the right track is default) before it replaces the original.
- Remuxed files keep the original's permissions and owner.
- Leftover temp files from a run that was killed outright are skipped with a warning.

### Changed

- `--backup` makes a hard link instead of copying the file.
- The overall progress bar moves while each file is remuxed.
- The `--dry-run` command is quoted, so it can be pasted into a shell.

### Project

- A pytest suite, run by GitHub Actions on every push and pull request.

## 2026-09-21 · First release

- Makes the stereo track play by default, without re-encoding: `.mkv`/`.webm` with mkvmerge, `.mp4`/`.m4v`/`.mov` with ffmpeg, and `.avi` by moving the stereo track first with `--avi-reorder`.
- Options: `--ext`, `--no-recursive`, `--dry-run`, `--backup`, `--prefer-lang` (to choose between several stereo tracks), `--avi-reorder`, `--force`, `--log-file` and `--no-progress`.
