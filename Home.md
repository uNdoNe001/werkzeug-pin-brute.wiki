usage: nohup python3 /tmp/pinbuster.py > /tmp/pinbuster.out 2>&1 &
disown

Will start from last pin attempted if killed or stopped

view progress via tail logs: tail -f /tmp/pinbuster.out


