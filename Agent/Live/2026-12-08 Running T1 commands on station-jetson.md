---
type: agent-live
date: 2026-12-08
---
# Running T1 commands on station-jetson

Plain version: T1 (camera vs PICO delay recording) needs two programs running on the station Jetson. First the XRoboToolkit PC-Service, which receives the PICO headset's controller data. Then the recording script `t1_record.sh`, which records camera and controller. This note lists each command and what every part of it does. All commands run on the Jetson after `ssh station-jetson` (never on the Mac). The first three commands are Martyn's own notes from 2026-12-04, moved here unchanged.

## 1. Start the XRoboToolkit PC-Service

```bash
cd /opt/apps/roboticsservice && QT_QPA_PLATFORM=offscreen nohup ./runService.sh &
```

Here is what each part of the command does:

- `cd /opt/apps/roboticsservice &&` moves into the service's folder. The `&&` means the next part only runs if the move worked.
- `QT_QPA_PLATFORM=offscreen` sets an environment variable for that one run. The service is a Qt program, which normally opens a window. The Jetson is used over ssh and has no screen attached, so `offscreen` tells Qt to draw nowhere instead of failing with "could not connect to display".
- `nohup` stops the program from being killed when your ssh session closes. Without it, closing the terminal would stop the service.
- `./runService.sh` is the start script, run from the current folder.
- `&` at the end puts the program in the background, so you get your prompt back instead of the terminal being tied up by the service.

## Kill The PC-Service

```bash
pkill -f RoboticsServiceProcess
```

## Check if The Service is Running

```bash
pgrep -af -i robotics
```

## 4. Start the T1 recording (dex1-1-handheld `software/sync/t1_record.sh`)

```bash
cd ~/dex1-1-handheld/software/sync && ./t1_record.sh
```

(Repo location on the Jetson: unverified, adjust the path to wherever the clone is.) The script itself runs this line (checked in the script):

```bash
~/venvs/xrobotoolkit/bin/python -u record_preview.py --camera /dev/video4 --size 848 480 --out ~/t1/recordings
```

- `~/venvs/xrobotoolkit/bin/python` uses the Python of the XRoboToolkit virtual environment (a private set of installed packages), so the recorder finds its libraries.
- `-u` prints output immediately instead of in batches, so you see messages live.
- `record_preview.py` runs the normal recorder and adds a live check page (picture with detected board corners, REC timer, controller and camera rates).
- `--camera /dev/video4` is the camera device the D435i appears as on the Jetson. Whether it is always `video4` is unverified; check after replugging.
- `--size 848 480` is the picture width and height in pixels.
- `--out ~/t1/recordings` is the folder where takes are saved. Copy them to the Mac afterwards (data rule), then delete them on the Jetson.
- Extra arguments after the script name are passed on to the recorder (`"$@"` in the script); which ones exist is unverified.
- `Ctrl-C` stops it; a take running at that moment is discarded.

## 5. Watch the live check page from the Mac

```bash
ssh -L 8080:localhost:8080 station-jetson
```

Then open http://localhost:8080 in the Mac browser.

- `ssh` opens the login to the Jetson.
- `-L 8080:localhost:8080` forwards port 8080 on the Mac to port 8080 on the Jetson, where the check page is served (the page listens only on the Jetson itself, so a tunnel is needed).

Sources: `dex1-1-handheld/software/sync/t1_record.sh` and `record_preview.py` (read 2026-12-08); PC-Service stop and port details also in [[2026-11-17 Station Jetson setup and install plan]]. Commands 1 to 3 were not re-run in this session (unverified today). Related: [[2026-11-30 Sync test plan]].
