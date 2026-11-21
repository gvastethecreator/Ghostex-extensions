# Changelog

## [0.3.0] - {PR_MERGE_DATE}

- First release: Cozy Studio's jobs in progress, failed batches, jobs to review,
  ChatGPT usage, unorganized Library images and Studio status in a sidebar
  section, a sidebar mode and a side panel.
- Rows open the exact batch or job in Studio, and the review row opens the jobs
  to review. Studio 0.2.0 and older open the workspace.
- Organize with an agent: a workspace's menu opens a new agent with an organize
  prompt ready to send. Without the agents.start permission the panel leaves
  the action out and says how to allow it.
- Light on Studio: with a Studio newer than 0.2.0 it reads Studio's jobs
  summary (about 2 KB) when a job changes state and follows Studio's agent
  event stream, which stops when Agent access is off. Studio 0.2.0 and older
  get one full jobs snapshot plus the UI event stream.
- Workers on the Studio tab: busy workers out of the total, the queue and each
  provider with work against its limit ("ChatGPT 3/8"), with a warning when
  provider dispatch is on hold or the Codex app-server is running. Read from
  Studio's health check every minute while jobs run, every 10 minutes when idle.
- Finds Studio on another port through the discovery file Studio writes.
