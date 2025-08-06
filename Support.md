# PurgePoint Support

Last updated: August 6, 2025

Welcome to the official support page for PurgePoint, the macOS utility for securely overwriting free disk space. If you need help, this page outlines the app’s core features, how they work, and how to contact support.

⸻

🧽 What is PurgePoint?

PurgePoint is a lightweight menu bar app that securely overwrites free space on your Mac or external drives. It’s designed to prevent recovery of deleted files by filling unused space with random or zeroed data.

⸻

⚙️ Core Features

✅ Secure Wipe

Overwrite free space using either:
	•	/dev/zero for a fast wipe with zeroes
	•	/dev/urandom for a more secure wipe with random data
You can choose your preference in Settings → Use Secure Wipe.

💾 Volume Selection

Choose which volumes to wipe.
	•	Internal drives (e.g., your Mac’s SSD)
	•	External SSDs or USB drives (supports ExFAT, APFS, HFS+, etc.)

Go to 💽 Choose Volumes to Wipe… in the menu to select drives. Selections are saved securely using macOS bookmarks.

🧯 Free Space Overwrite

When you initiate a wipe:
	•	A hidden folder is created (bigfilefill)
	•	A large dummy file fills available space
	•	Once the drive is full, the file and folder are deleted

This process does not touch your existing files.

🔐 Leave Safety Buffer

Optionally reserve 2 GB of free space to avoid completely filling the drive.
Enable via Settings → Leave 2 GB of Free Space.

📜 Wipe Log

View the most recent log from the menu under 📜 View Last Log. This shows success messages or errors from your last wipe.

🔔 Notifications

You’ll receive a macOS notification when a wipe finishes.

⸻

🛠️ Advanced Notes
	•	PurgePoint runs entirely offline.
	•	It does not scan your files or transmit data.
	•	Requires Full Disk Access to detect and access mounted volumes.
	•	All operations are executed using Apple’s built-in dd command.

⸻

📧 Need Help?

For questions, issues, or feature suggestions, email:

purgepoint@icloud.com

We aim to respond within 48 hours.