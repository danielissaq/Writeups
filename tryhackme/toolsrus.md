# ToolsRus (TryHackMe)

A Tomcat box: find a username in an exposed directory, brute force HTTP basic auth, reuse the password on Tomcat Manager, and deploy a WAR shell. Tomcat was running as root, so the shell was root straight away.

## Target

- Linux (Ubuntu)
- Apache HTTP Server on 80, Apache Tomcat on a higher port
- Server header: Apache-Coyote/1.1

## What I did

**Enumeration.** Scanned the host and found the Apache web server and a separate Tomcat instance on a higher port.

**Directory brute force.** Ran gobuster against port 80 and found two directories:

- `/guidelines/` was readable and contained a note that named a user, `bob`.
- `/protected/` returned `401 Unauthorized` and prompted for HTTP basic auth.

**Cracking basic auth.** With `bob` as the username, I brute forced `/protected/` with hydra against a wordlist and recovered his password (left out here, it is a room answer).

```bash
hydra -l bob -P rockyou.txt <IP> http-get /protected/
```

**Tomcat Manager.** Bob had reused the same password on the Tomcat Manager app on the higher port. The script API (`/manager/text`) returned `403`, because his account only had the GUI manager role, not `manager-script`.

**WAR shell.** Because the GUI upload still worked, I used the `tomcat_mgr_upload` module. It logs in through the web form, pulls the CSRF token out of the page, and uploads a WAR holding a Java reverse shell. The app deployed it and the callback landed a Meterpreter session.

**Post exploitation.** `whoami` returned `root`, so no privilege escalation was needed. The root flag was readable directly.

```bash
cat /root/flag.txt
```

## What a defender should change

- **Do not reuse passwords across services.** The only reason a leaked web user became full compromise is that `bob` used the same password on Tomcat Manager.
- **Do not run Tomcat as root.** It should run as a low privilege service account such as `tomcat`, so that code execution in the app does not mean instant root.
- **Do not expose the manager app, and do not leave default files in place.** The `/guidelines/` note and the open manager were both things that should never have been reachable.
