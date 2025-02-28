# Welcome to the CoreBench wiki!
## About CoreBench
- CoreBench is a program developed by TriTech that aims to determine the performance of your system with real-world simulations and calculations.
- It is designed for use on Linux-based systems primarily, as on Windows and other untested operating systems there may be many conflicts that make it completely impractical and non-representative of true performance.
## Installation
CoreBench has dependencies, all listed within ```requirements.txt```<br>
You can install these with: 
```bash
pip install -r requirements.txt
```
In the case of encountering an error with ```externally managed environment``` make a new virtual environment, or install with sudo. I recommend making a virtual environment because it can prevent conflicts with other applications.<br>
```bash
sudo apt install python3-venv
```
Then create the venv...
```bash
python -m venv CoreBench
```
```bash
source CoreBench/bin/activate
```
```bash
pip install -r requirements.txt
```
```bash
python3 corebench.py
```
