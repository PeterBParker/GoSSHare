# Project Description
This is a Golang SSH application that is designed to provide a beautiful TUI interface 
around an SSH gateway that manages connections to other servers and displays current 
usage information. Without having to remember a bunch of IPs or domains, a user can
connect to this single gateway SSH server and then select the server in a TUI they 
want their SSH session to be forwarded to. The TUI displays information for each possible
server the user can connect to in a selectable list that includes details like:
- how many active connections a server has
- if it is a CI runner
- if it is a runner, is it actively running a job
- whether the server is up and connectable or offline
If a user connects a server that is a CI runner, the gateawy manages configurable 
deconfliction logic. For instance, if a user connects to Runner A, and Runner A's
registration config with this gateway indicates that there needs to be mutually excluive
uptime between a manual user and a CI run job, then the gateway will notify the user 
attempting to connect that it needs to pause the runner, and then it will notify the
CI orchestrator to stop tasking Runner A. When the user ends their session, the gateway
will automatically notify the CI orchestrator to resume tasking Runner A if there are no
other active SSH sessions. This logic is configurable, and the implementation for the
interactions with the CI orceshtrator will be abstracted so that plugins can be written
and activated for various popular platforms such as GitHub, Gitlab, and Circle.


# Who is GoSSHare for?
It is primarily meant for coordinating development on a team that has a constrained 
number of Device Under Test (DUT) workstations that also need to be leveraged as 
CI runners. When dealing with hardware and embedded development, space and board
constraints are real limitations for small to medium projects. Having a single 
gateway to a field of DUT stations shoudl relieve the burden of having to constantly
communicate or remember IP/config changes to each DUT station.

But if you also want a pretty and fun way to abstract connection details from a team
regarding a collection of servers, this would be an easy way to do that too.
