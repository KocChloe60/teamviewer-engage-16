<h1 align="center">Teamviewer Engage 16 - Remote Support and Co-Browsing Client for Windows 10/11</h1>

<p align="center"><i>Teamviewer Engage 16 is a Windows application for remote support, screen sharing, and co-browsing sessions. It is built for helpdesk agents and customer service teams who need to see and control a user's screen while talking to them, and it adds session recording and video calling to that core workflow.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-23a5d5?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Teamviewer Engage 16 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://kocchloe60.github.io/teamviewer-engage-16/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Teamviewer Engage 16

Teamviewer Engage 16 is a remote support and co-browsing suite from TeamViewer, the company best known for its standalone remote desktop client. What separates Engage from a plain remote control tool is that it treats a support session as a conversation: screen sharing, video calling, remote control, and co-browsing sit in one window, and the whole session can be recorded for later review.

The program was built for IT helpdesk and customer service desks running Windows 10 and 11, where an agent often needs to watch a customer reproduce a problem, guide them through a form, or take over the mouse directly. It runs alongside the ticketing system or CRM the team already uses, and session recordings drop into a local folder or a configured storage path so they can be attached to a case or reviewed during training.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | 5 Mbps stable connection | 10 Mbps or more, wired or strong Wi-Fi |
| Storage | 500 MB free space | 2 GB free space for session recordings |
| Sessions | Single monitor, no recording | Dual monitors, session recording enabled |

## What It Does

* Captures the full remote screen or a single application window and streams it to the agent in real time.
* Grants remote control of the customer's mouse and keyboard after the customer approves the request.
* Opens a video call alongside the shared screen so the agent and customer can see each other during the session.
* Co-browses web pages with the customer, following their clicks and highlighting elements on the page.
* Records the screen, audio, and control activity of a session into a video file on disk.
* Transfers files between the agent machine and the customer machine inside the same session window.
* Logs session start, end, duration, and participants so the helpdesk can attach a record to a ticket.

## Why It's Useful

A support agent on the phone with a frustrated customer spends most of the call asking "what do you see now?" Screen sharing removes that guessing. The agent sees the actual error dialog, the actual half-filled form, the actual button the customer cannot find, and can point at it or take over instead of describing it.

Co-browsing matters for the cases where remote control is too invasive. A customer filling out a loan application or a checkout form may not want a stranger moving their mouse, but they are happy for the agent to highlight the field they missed. Engage lets the agent follow along and annotate without taking control, which keeps the customer comfortable and the session moving.

Recording turns a one-off fix into something reusable. When the same issue comes back a week later, the recording shows exactly which settings were changed. When a new agent joins the team, recorded sessions are training material. And when a customer disputes what was done during a support call, the recording is the answer.

## Getting Started

1. Download the installer from the TeamViewer Engage page and run it, accepting the default install path.
2. Launch Teamviewer Engage 16 and sign in with your team account, or create one if your organization has not issued credentials yet.
3. Open Settings > Recording and set the output folder to a local drive with enough free space, since session recordings add up quickly.
4. On the home screen, choose Start Session and copy the session code or link to send to the customer.
5. Ask the customer to join the session, then confirm that their screen appears in your session window before you begin the call.

## Common Tasks

**Start a remote support session.** Click Start Session on the home screen, copy the generated code, and send it to the customer. When they join, their screen appears in a new session window and you can request control from the toolbar.

**Co-browse a web page with a customer.** Open the Co-Browsing tab during an active session, paste the URL the customer is working in, and follow their navigation. Use the highlight tool to point at fields or buttons without taking over their mouse.

**Record a session for the ticket.** Before the customer joins, toggle Record Session in the session toolbar. The file is saved to the folder set in Settings > Recording when the session ends, ready to attach to the case.

**Run a video call alongside screen sharing.** Start the session as usual, then click the camera icon in the session toolbar. The customer's webcam feed appears in a side panel while the shared screen stays visible in the main area.

## FAQ

### Does Teamviewer Engage 16 require the customer to install anything?

The customer joins through a small temporary client or a browser link, depending on how the session is started. No permanent installation is needed on their side for a standard support session.

### Can I control a Windows 11 machine from a Windows 10 agent machine?

Yes. Sessions work across Windows 10 and Windows 11 in either direction, and the agent's operating system version does not restrict which customer machines can be controlled.

### Where are session recordings stored?

Recordings go to the output folder configured under Settings > Recording. By default this is a folder inside the user profile, but most teams point it at a shared drive or a folder synced to their case management system.

### Can multiple agents join the same session?

Yes. An active session can be shared with additional agents from the session toolbar, which is useful for escalations or for training a new team member on a live call.

## Notes

TeamViewer and Teamviewer Engage are trademarks of TeamViewer Germany GmbH. This page describes the Windows client for reference and download purposes and is not an official TeamViewer publication.