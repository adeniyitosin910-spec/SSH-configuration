My Server & Monitoring Journey – What I’ve Learned

Wow, looking back, I’ve learned so much since I started this class! Here’s a recap of everything I’ve explored and practiced so far.

1. Connecting to a Linux Server (SSH Basics)

I learned how to connect to a Linux server using SSH, which is the gateway to managing a server remotely. I even changed the default SSH port from 22 to a custom number to make my server more secure. Along the way, I learned how to fix key-related issues and test connections.

Key commands I used:

# Edit SSH configuration
sudo nano /etc/ssh/sshd_config

# Restart SSH service after changes
sudo systemctl restart ssh

# Connect to server using custom port
ssh username@server_ip -p <custom_port>
2. Checking CPU and Server Performance

I learned how to check what my server is doing at any moment:

CPU information
lscpu
cat /proc/cpuinfo
Real-time CPU and memory usage
top        # Basic real-time view
htop       # Interactive, per-core view (install with: sudo apt install htop)
Memory usage
free -h
Load average
uptime
cat /proc/loadavg
One-liner snapshot command
echo "CPU Info:" && lscpu | grep -E 'Model name|Socket|CPU\(s\)' && echo && top -b -n1 | head -5
3. Installing and Using Datadog

Installing Datadog was a game-changer. I connected my server to Datadog to see CPU, memory, disk, and network metrics live.

Installation commands:

# Update packages
sudo apt update
sudo apt install -y curl gnupg

# Install Datadog Agent (replace <YOUR_API_KEY> with your actual key)
DD_API_KEY="<YOUR_API_KEY>" bash -c "$(curl -L https://s3.amazonaws.com/dd-agent/scripts/install_script.sh)"

# Verify agent is running
sudo datadog-agent status
sudo systemctl status datadog-agent

# Optional: Enable process-level monitoring
sudo datadog-agent config set process_agent_enabled true
sudo systemctl restart datadog-agent

Next steps I practiced:

Viewing my server on the Datadog dashboard
Setting up alerts (e.g., CPU > 80%)
Watching metrics in real-time
4. Email Tips for Practice

I learned that while Datadog recommends a business email, for practice, my personal email works perfectly. I also learned the Gmail alias trick:

yourname+datadog@gmail.com

This lets me keep practice notifications separate while looking professional.

5. Troubleshooting & Advanced Skills

I learned some sysadmin essentials:

Check logs to troubleshoot issues
sudo tail -f /var/log/auth.log
Open firewall for custom SSH port
sudo ufw allow <custom_port>/tcp
sudo ufw status
Quick one-liner commands to combine metrics
echo "CPU & Memory Snapshot:" && top -b -n1 | head -10
Achievements & Highlights
Changed SSH ports and solved key issues.
Checked CPU, memory, and load effectively.
Installed Datadog, connected my server, and saw live metrics.
Set up alerts and dashboards for real-time monitoring.
Learned email tricks for SaaS testing without a business domain.

Honestly, it’s exciting to see all these pieces come together. I feel like I can actually manage a server confidently, monitor its performance, and respond quickly if anything goes wrong.
