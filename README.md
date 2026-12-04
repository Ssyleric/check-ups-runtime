# UPS runtime alert (NUT) with Discord notification

⏱️ **Purpose**
Monitor the **remaining runtime** (*battery.runtime*, in seconds) of a **UPS** exposed by **NUT** (`upsc`).
- If the runtime is **below 750 s**, send **one Discord alert** (only once while the condition lasts), log the event, then **disable** the next alerts with a **state file**.
- When the runtime goes back **to 750 s or more**, the state file is **reset**, so a new alert can be sent if the level drops again.

---

## 🧩 How it works (summary)
1. Retrieve the metrics with:
   ```bash
   upsc apc@localhost
   ```
   Fields used: `ups.status`, `battery.runtime`, `battery.charge`, `device.model`.
2. If `battery.runtime < 750`:
   - If **no previous alert** was sent (file `/tmp/ups-runtime-alert.sent` **absent**) → **send** a **Discord** message, **write** to `/var/log/ups-shutdown.log`, then **create** the state file.
   - If the state file **exists**, **no** further alert is sent (anti-spam).
3. If `battery.runtime ≥ 750`:
   - **Delete** the state file (reset), which allows a new alert at the next drop.

---

## ✅ Requirements
- **NUT** (Network UPS Tools) installed and configured (`upsd` service and working `upsc`).
- A **UPS** declared and reachable under the name **`apc@localhost`** (APC Smart-UPS 750 on the PVE host; adapt if needed).
  Quick test:
  ```bash
  upsc apc@localhost | head -n 20
  ```
- **Outbound HTTP** access to the **Discord webhook** URL.
- **`jq`** to serialize the JSON (the script assumes `jq` is present).

---

## 🔧 Variables (in the script)
| Variable | Default | Description |
|--------------|-------------------------------------------|-------------|
| `WEBHOOK` | `<WEBHOOK_URL>` | **Discord webhook** URL (replace with yours). |
| `LOGFILE` | `/var/log/ups-shutdown.log` | **Log** file of the alerts sent. |
| `STATEFILE` | `/tmp/ups-runtime-alert.sent` | **Flag** that prevents repeated alerts while the condition lasts. |

> ℹ️ The **threshold** is **fixed** at **750 seconds** in this script. Edit the line `if [[ "$RUNTIME" -lt 750 ]]; then` to change the value.
> The UPS reports `battery.runtime.low` = 600 s (`upsc apc@localhost battery.runtime.low`). The alert is sent before this level.

---

## 📦 Installation
1. Copy the script:
   ```bash
   install -m 0755 check-ups-runtime.sh /home/scripts/check-ups-runtime.sh
   ```
2. Edit the `WEBHOOK` variable with your URL.
3. Create the log file if needed:
   ```bash
   touch /var/log/ups-shutdown.log
   ```

> 💡 `/home/scripts` is the reference folder for scripts.

---

## ▶️ Manual use
```bash
/home/scripts/check-ups-runtime.sh
```
- If `upsc` returns a runtime **below 750**, one alert is sent **only once** (because `STATEFILE` is created).
- When the runtime goes back above the threshold, the alert is **re-armed**.

---

## ⏱️ Scheduling (cron)
Example: **every 2 hours** (minute 2), as deployed on the PVE host:
```cron
2 */2 * * * bash /home/scripts/check-ups-runtime.sh
```
- A shorter interval gives faster alerts, for example **every minute**:
  ```cron
  * * * * * /home/scripts/check-ups-runtime.sh
  ```
- The **flag** system (`STATEFILE`) prevents **alert flooding**.
- Redirect to a log if you want to keep the execution history:
  ```cron
  * * * * * /home/scripts/check-ups-runtime.sh >> /var/log/check-ups-runtime.cron.log 2>&1
  ```

---

## 🔔 Discord notification format
Short message, compatible with the **2000 character limit** (the message text is in French, as in the script):
```
⏱ <hostname> — ⚠️ Autonomie critique UPS à <date>
🔋 Batterie : <battery.charge> %
⏳ Autonomie : <battery.runtime> sec
🖥️ Modèle : <device.model>
```
- Sent with `jq -n --arg content` and then `curl -H "Content-Type: application/json"`.

---

## 🧪 Checks and tests
1. **NUT in place**:
   ```bash
   systemctl status nut-server nut-monitor 2>/dev/null || true
   upsc apc@localhost | egrep 'ups.status|battery.runtime|battery.charge|device.model'
   ```
2. **Single alert**:
   - Simulate a **low runtime** (a real test by unplugging the mains is **at your own risk**).
   - Run the script several times: only **one alert** must be sent while `STATEFILE` exists.
3. **Reset**:
   - When `battery.runtime` goes back to 750 or more, check that `STATEFILE` is **deleted**.

> ⚠️ Avoid unplugging the mains on a production system without a validated operating procedure.

---

## 🧰 Troubleshooting
- **No `upsc` output**:
  - Check the **NUT configuration**, the UPS name (`apc@localhost`) and the access rights.
- **No Discord alert**:
  - Check `WEBHOOK`, DNS and outbound network, and read `LOGFILE`.
- **Alert cannot be re-armed**:
  - Delete the flag manually: `rm -f /tmp/ups-runtime-alert.sent`.

---

## 🔒 Security and impact
- Read-only access to the **NUT** metrics (no shutdown action).
- The **cron frequency** and the **threshold** must match your operating constraints.
- The log `/var/log/ups-shutdown.log` can contain timestamps of sensitive events: manage access.

---

## ✨ Suggested improvements (optional)
- Make the **threshold configurable** with an environment variable (e.g. `RUNTIME_THRESHOLD`, default 750).
- Add a timed **cooldown** (e.g. no more than one alert every X minutes, even after a reset).
- Add the **mains state** (`input.voltage`, `ups.load`, etc.) to the message.
- Attach the **log** (`curl -F` method) if you want to keep it on the Discord side.

---

## 🗑️ Uninstall
```bash
crontab -e # remove the entry if added
rm -f /home/scripts/check-ups-runtime.sh /tmp/ups-runtime-alert.sent /var/log/check-ups-runtime.log
```

---

## 📄 License
Internal use. Adapt to your security policy.
