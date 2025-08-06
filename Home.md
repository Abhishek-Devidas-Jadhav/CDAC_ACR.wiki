Welcome to the CDAC_ACR wiki!
Here are steps to install this project
# Introduction
# Prerequisite
- OS: Debian based
- RAM: 16GB
## Install (for all)
1. python-full
	```bash
	apt install python3-full
	```
	- Also use Python 3.10 or above since we use match-case statement
2. python-venv
	- Automatically installed if `python3-full` is installed.
	- To manually install (optional):
	```bash
	apt install python3.12-venv
	```
	- creating virtual environment
	```bash
	python -m venv /home/a/venv
	```
	- Command to activate virtual environment
	```bash
	source /home/a/venv/bin/activate
	```
	- For more info on python-venv visit: [https://docs.python.org/3/library/venv.html](https://docs.python.org/3/library/venv.html)
## Install for client
1. Python modules
	```bash
	pip install pyautogui pillow
	```
2. Install apt packges
	```bash
	apt install gnome-screenshot
	```
## Disable screen saver, auto locking and other power saving optimisations
Disable all screen saver and power saving optimisations at least on client where data is being recorded.
