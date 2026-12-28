Nagios Interview Revision Sheet
DevOps / SRE | Quick Reference
1. Nagios Basics
Topic	Quick Answer
Nagios	Open-source infrastructure and service monitoring tool
Nagios Core	Central monitoring engine
Nagios XI	Commercial version with advanced dashboards and reporting
NRPE	Executes monitoring plugins on remote Linux servers
Nagios Plugins	Check CPU load, disk, HTTP, SSH, processes, etc.
Default NRPE Port	TCP 5666
Web Dashboard	Accessible through Apache
Active Check	Nagios initiates monitoring
Passive Check	External system submits monitoring results
2. Nagios Architecture

Monitoring flow:

Nagios Core schedules a check.
Nagios communicates with NRPE on the remote server.
NRPE executes the configured plugin.
Plugin returns the monitoring result.
Nagios updates the dashboard.
Nagios sends notifications when configured alert conditions are met.

Remember: Network checks such as HTTP and SSH can run directly from Nagios without NRPE.

3. Nagios Monitoring States
State	Exit Code	Meaning
OK	0	Service healthy
WARNING	1	Potential problem
CRITICAL	2	Serious problem
UNKNOWN	3	Unable to determine status

Host states: UP, DOWN, UNREACHABLE.

SOFT vs HARD State
SOFT: Problem detected, retry attempts still in progress.
HARD: Problem confirmed after configured attempts or another hard-state transition.
Notifications are generally triggered for HARD states.
4. Important Nagios Configuration Files

For a source installation:

File	Purpose
nagios.cfg	Main configuration
commands.cfg	Monitoring commands
contacts.cfg	Alert recipients
templates.cfg	Reusable configurations
resource.cfg	Macros and sensitive configuration
cgi.cfg	Web interface settings

Common configuration locations:

# Source installation
/usr/local/nagios/etc/

# Ubuntu package installation
/etc/nagios4/

5. Important Nagios Commands

Check Nagios status:

sudo systemctl status nagios4


Restart Nagios:

sudo systemctl restart nagios4


Validate configuration:

sudo nagios4 -v /etc/nagios4/nagios.cfg


Reload configuration:

sudo systemctl reload nagios4


Check NRPE status:

sudo systemctl status nagios-nrpe-server


Test remote NRPE connectivity:

/usr/lib/nagios/plugins/check_nrpe -H 10.0.2.10


Check remote disk:

/usr/lib/nagios/plugins/check_nrpe \
-H 10.0.2.10 -c check_disk


These commands assume an Ubuntu package-based installation.

6. Common Monitoring Plugins
Plugin	Monitoring Purpose
check_ping	Network connectivity
check_http	Website/application availability
check_ssh	SSH availability
check_disk	Disk free space
check_load	Linux system load
check_procs	Process count
check_users	Logged-in users
check_nrpe	Remote checks through NRPE

Important: check_load measures system load average, not CPU utilization percentage.

7. How to Add a Linux Server

On the remote server:

Install NRPE and monitoring plugins.
Configure allowed_hosts.
Define monitoring commands.
Restart NRPE.
Allow TCP 5666 from the Nagios server.

On the Nagios server:

Create host definition.
Create service definitions.
Configure check commands.
Validate configuration.
Reload Nagios.
Verify monitoring results.
8. Important Configuration Examples
Host Definition
define host {
    use         generic-host
    host_name   app-server-1
    alias       Application Server
    address     10.0.2.10
}

Service Definition
define service {
    use                     generic-service
    host_name               app-server-1
    service_description     Disk Usage
    check_command           check_nrpe!check_disk
}


Requires the referenced templates and check_nrpe command to be defined.

NRPE Disk Check
command[check_disk]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /

Warning: Below 20% free space
Critical: Below 10% free space
9. Most Important Troubleshooting Scenarios
Problem	Troubleshooting
Server shows DOWN	Check connectivity, host IP, firewall, host-check command
NRPE connection refused	Check NRPE service, port 5666, security groups
Service shows UNKNOWN	Check plugin path, permissions, command arguments
False CRITICAL alerts	Verify thresholds, endpoints, timeouts
Email alerts not received	Check contacts, notification settings, SMTP
Nagios won't start	Validate configuration and inspect logs
HTTP check fails	Verify URL, port, response and connectivity
10. Production Best Practices

Remember these 10 points:

Run Nagios on a dedicated monitoring server.
Use private networking for NRPE.
Restrict port 5666 to authorized monitoring servers.
Secure the dashboard with HTTPS.
Use templates for reusable configurations.
Automate deployment using Ansible.
Maintain configuration in Git.
Configure appropriate alert thresholds.
Use scheduled downtime during maintenance.
Back up configuration and monitor Nagios itself.
11. Nagios vs Prometheus vs CloudWatch
Nagios	Prometheus	CloudWatch
Check-based monitoring	Time-series metrics	AWS observability
Uses plugins	Uses exporters	Uses AWS integrations
Host/service availability	Application and infrastructure metrics	AWS metrics, logs, alarms
Self-managed Core	Commonly self-managed	AWS-managed
12. Top 10 Interview Questions to Revise
What is Nagios? Centralized infrastructure and service monitoring.
What is NRPE? Remote execution of Nagios plugins.
Active vs passive checks? Nagios-initiated vs externally submitted results.
SOFT vs HARD states? Temporary/unconfirmed vs confirmed states.
How do you monitor Linux servers? NRPE, plugins, host and service definitions.
How do you monitor applications? HTTP checks and application health endpoints.
How do you troubleshoot NRPE? Service, port, firewall, allowed hosts and logs.
How do you configure alerts? Contacts, groups, notification rules and mail delivery.
How do you monitor 100 servers? Templates, host groups, Ansible and Git.
How do you secure Nagios? HTTPS, private networking, restricted access and updates.
⭐ 30-Second Interview Answer

Nagios is an infrastructure monitoring tool used to monitor servers, applications, networks, and services.

We configure a centralized Nagios server and install NRPE with monitoring plugins on remote Linux servers.

Nagios executes checks for CPU load, memory, disk usage, HTTP, SSH, and application availability.

Based on the monitoring results, Nagios displays service health and sends configured notifications when problems occur.

In production, we use reusable templates, automate configurations with Ansible, maintain them in Git, and configure proper alert thresholds to reduce false alerts.

