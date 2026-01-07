# bombsquad-server
BombSquad headless server running 24/7
import subprocess
import time

while True:
     
    subprocess.call(["./BombSquad_Server"])
    time.sleep(5)
    #!/bin/bash
chmod +x BombSquad_Server
./BombSquad_Server
