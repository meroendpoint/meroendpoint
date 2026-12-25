[![MERO Endpoint](https://raw.githubusercontent.com/meroendpoint/intune-remediation-scripts/main/assets/mero-endpoint.png)](https://meroendpoint.com)

## Application vulnerability remediation for Windows estates

MERO Endpoint clears the application findings that stay on your Defender or Tenable report: old runtimes, per-user installs, out-of-support agents and apps that will not patch. We script the fix, package it for Microsoft Intune and roll it out.

- **What we fix:** [meroendpoint.com/what-we-fix](https://meroendpoint.com/what-we-fix)
- **Intune app packaging:** [meroendpoint.com/intune-app-packaging](https://meroendpoint.com/intune-app-packaging)
- **Threat watch:** [live list of exploited vulnerabilities](https://meroendpoint.com/threat-watch)
- **Notes from the field:** [write-ups of real fixes](https://meroendpoint.com/notes)

## Featured: MERO Deploy

**A simpler alternative to PSAppDeployToolkit, written in plain PowerShell.** One script, a logo and your installer. No toolkit to ship and nothing new to learn.

<a href="https://github.com/meroendpoint/intune-remediation-scripts/tree/main/Win32-Apps/MERO-Deploy-VLC"><img src="https://raw.githubusercontent.com/meroendpoint/intune-remediation-scripts/main/assets/mero-deploy-window.png" alt="MERO Deploy warning window with the MERO Endpoint logo, a countdown and Continue now and Defer buttons" width="420"></a>

- ✅ Your logo on the warning window
- ✅ Users can defer up to 3 times
- ✅ 15 minute countdown, and it carries on as soon as they close the app
- ✅ Skips the install when the version is already there
- ✅ Tells the user when it has finished
- ✅ Space for your own steps, such as a prerequisite

**[Read the guide](https://meroendpoint.com/mero-deploy)** · **[VLC script](https://github.com/meroendpoint/intune-remediation-scripts/tree/main/Win32-Apps/MERO-Deploy-VLC)** · **[MSI example (Node.js)](https://github.com/meroendpoint/intune-remediation-scripts/tree/main/Win32-Apps/MERO-Deploy-NodeJs)**

## Free scripts

[**intune-remediation-scripts**](https://github.com/meroendpoint/intune-remediation-scripts) holds short PowerShell detection and remediation scripts for Intune, all in one simple pattern: a header, a Settings block you change, and a Script block that does the work.

The more in-depth work, such as complex multi-stage remediations and packaging wrappers, sits in our private library. [Get in touch](https://meroendpoint.com/contact) if you need one of those.
