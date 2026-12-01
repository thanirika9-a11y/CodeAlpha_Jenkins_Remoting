# Jenkins Remoting – CodeAlpha DevOps Internship

## Project Overview
This project demonstrates Jenkins Remoting by configuring a Jenkins Controller and a separate Jenkins Agent on Windows 11. The agent connects to the controller using WebSocket communication and executes jobs remotely.

## Technologies Used
- Jenkins 2.593
- Java 21 (Agent)
- Java 25 (Controller)
- Jenkins Remoting
- Windows 11
- PowerShell

## Project Implementation
1. Installed and configured Jenkins.
2. Created a Jenkins Controller.
3. Created a Permanent Agent named `CodeAlpha-Agent-2`.
4. Configured the agent with the label `codealpha-agent`.
5. Connected the agent to the controller using WebSocket.
6. Created a Freestyle project to test remote execution.
7. Executed Windows batch commands on the agent.

## Test Results
- Agent connection: Successful
- Remote job execution: Successful
- Java version detection: Successful
- Build status: SUCCESS

## Verification
The Jenkins Console Output confirmed:

`Building remotely on CodeAlpha-Agent-2`

`Finished: SUCCESS`

## Screenshots
Screenshots of the Jenkins node status, agent connection, build history, and successful remote execution are included in this repository.

## Learning Outcomes
- Understanding Jenkins Controller and Agent architecture.
- Configuring Jenkins Remoting.
- Connecting agents using WebSocket.
- Executing jobs on remote agents.
- Monitoring build execution through Jenkins Console Output.

## Internship
**CodeAlpha – DevOps Internship**

## Author
Thanirika G
