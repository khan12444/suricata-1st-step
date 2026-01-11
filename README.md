# suricata-1st-step


🧱 Architecture

Suricata → Generates IDS alerts (eve.json)

Wazuh Agent → Reads Suricata logs

Wazuh Manager / Indexer / Dashboard → Displays alerts

1️⃣ Install Suricata (on monitored host)
sudo apt update
sudo apt install suricata -y


Verify:

suricata -V

2️⃣ Identify correct network interface (VERY IMPORTANT)

Suricata failed earlier because eth0 does not exist.

Run:

ip -br a


Example output:

lo               UNKNOWN
ens33            UP


👉 Remember your interface name (e.g. ens33)

3️⃣ Configure Suricata

Edit config:

sudo nano /etc/suricata/suricata.yaml

🔹 A) Set interface

Find:

af-packet:
  - interface: eth0


Change to:

af-packet:
  - interface: ens33   # <-- use YOUR interface

🔹 B) Enable EVE JSON logging

Ensure this exists and is enabled:

outputs:
  - eve-log:
      enabled: yes
      filetype: regular
      filename: eve.json

🔹 C) Rules path (important)

Ensure:

default-rule-path: /var/lib/suricata/rules

rule-files:
  - suricata.rules


Save & exit.

4️⃣ Download Suricata rules (Emerging Threats)

⚠️ Do NOT install suricata-update via apt (already included).

Run:

sudo suricata-update --no-test


Verify rules:

ls -lah /var/lib/suricata/rules/


You should see:

suricata.rules
emerging-*.rules

5️⃣ Test Suricata configuration
sudo suricata -T -c /etc/suricata/suricata.yaml


✅ Expected:

Configuration provided was successfully loaded


⚠️ If it hangs → press Ctrl+C (normal on some systems)

6️⃣ Start Suricata service
sudo systemctl reset-failed suricata
sudo systemctl enable suricata
sudo systemctl restart suricata
sudo systemctl status suricata --no-pager


✅ Must show:

Active: active (running)

7️⃣ Verify Suricata logs are generated
sudo ls -lah /var/log/suricata/
sudo tail -n 5 /var/log/suricata/eve.json


If eve.json exists → Suricata is working.

8️⃣ Generate test traffic

Run from another machine or same host:

sudo nmap -sS -p 1-1000 <TARGET-IP>


Then check:

sudo tail -n 20 /var/log/suricata/eve.json


You should see alerts like:

"event_type":"alert"
"signature":"ET SCAN Nmap"

9️⃣ Configure Wazuh Agent (on Suricata host)

Edit:

sudo nano /var/ossec/etc/ossec.conf


Add inside <ossec_config>:

<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>


Restart agent:

sudo systemctl restart wazuh-agent
sudo systemctl status wazuh-agent --no-pager

🔟 Verify logs are reaching Wazuh Manager

On Wazuh Manager:

sudo tail -n 50 /var/ossec/logs/archives/archives.json | grep suricata

1️⃣1️⃣ View alerts in Wazuh Dashboard

Dashboard →
📍 Security Events → Discover

Search:

suricata


or:

rule.groups:suricata


You should now see:

Nmap scans

Port scans

IDS alerts

❗ Common Problems & Fixes
❌ Suricata service fails

✔ Interface name wrong → fix Step 2 & 3

❌ No eve.json

✔ Suricata not running
✔ eve-log disabled

❌ No rules loaded

✔ Run sudo suricata-update

❌ Logs in dashboard but no Suricata alerts

✔ Wazuh Agent not restarted
✔ Wrong log path

✅ Final Checklist

 Suricata running

 Rules installed

 eve.json populated

 Wazuh agent reading log

 Alerts visible in dashboard
