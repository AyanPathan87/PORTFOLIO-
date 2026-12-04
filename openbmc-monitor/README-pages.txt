Portfolio page: recorded from the Pi
====================================
Files (put both in one folder of your GitHub Pages repo, for example  openbmc-monitor/ ):
  index.html     the monitor page (same design as the Pi's page, plus a "recorded" mode)
  recorded.json  20 real readings and the trend model, taken from the Raspberry Pi on 4 Dec 2026, 11:19-11:20

Open  https://<your-name>.github.io/<repo>/openbmc-monitor/  on a laptop or a phone.
It cannot reach the Pi over the internet, so it replays the recorded readings and says so
("recorded" pill, and "Recorded from the Pi on 4 Dec 2026, not live" under the table).
If recorded.json is missing, it falls back to simulated data and says "demo".

To publish:  copy the two files into the repo folder, git add, git commit, git push.
