# Windows Endpoint Troubleshooting & Administration

## Project Overview

This project is a hands-on Windows 11 endpoint administration and troubleshooting lab that simulates common technical support incidents in an enterprise IT environment. It focuses on developing practical experience in diagnosing workstation issues, identifying root causes, implementing corrective actions, verifying system functionality, and maintaining technical documentation.

This lab simulates the responsibilities of an IT support technician who investigates and resolves these issues while maintaining accurate documentation of the troubleshooting process.

## Business Scenario

An organization's employees rely on Windows workstations to access network resources, business applications, and internet services. However, they encounter workstation configuration issues, network connectivity failures, and operating system problems that disrupt their productivity.

Each simulated incident is documented as an individual support ticket containing the reported issue, investigation process, technical findings, corrective actions, and supporting evidence.

## Project Objectives

- Develop practical Windows endpoint troubleshooting skills.
- Diagnose network connectivity and DNS-related issues.
- Investigate workstation configuration problems.
- Practice systematic root cause analysis.
- Verify system functionality following corrective actions.
- Develop professional incident documentation.
- Build experience with Windows administrative tools.

## Lab Environment

| Component | Configuration |
|-----------|---------------|
| Hypervisor | Oracle VirtualBox |
| Workstation | Windows01 |
| Operating System | Windows 11 Pro |
| Architecture | x64 |
| Memory | 4 GB |
| Processor | 1 Virtual CPU |
| Network Configuration | NAT |

## Implementation Summary

### Phase 1: Windows Workstation Configuration

Configured a Windows 11 Pro virtual workstation using Oracle
VirtualBox to establish an isolated environment for endpoint
administration and troubleshooting.

Verified the operating system, system architecture, memory
allocation, and workstation configuration.

### Phase 2: Network Connectivity Troubleshooting

Simulated a workstation network connectivity failure and
investigated the issue using Windows Network Connections
and command-line networking utilities.

The investigation identified a disabled Ethernet adapter
as the cause of the connectivity failure.

After the adapter was enabled, network connectivity was tested
by verifying IP configuration, external IP connectivity,
and hostname resolution.

Supporting screenshots and technical findings were recorded
in the corresponding incident ticket.

## Incident Documentation

| Ticket | Description | Status |
|--------|-------------|--------|
| [INC-001](tickets/INC-001-Network-Connectivity.md) | Network Connectivity Troubleshooting | In Progress |

Each incident ticket documents the troubleshooting process,
technical findings, corrective actions, and supporting evidence.

## Tools and Utilities Used

| Tool | Purpose |
|------|---------|
| Oracle VirtualBox | Virtual workstation deployment |
| Windows Network Connections | Network adapter investigation and configuration |
| Command Prompt | Command-line troubleshooting |
| ipconfig | IP configuration verification |
| ping | Network connectivity testing |
| nslookup | DNS resolution investigation |

## Skills Demonstrated

- Windows 11 virtual workstation configuration
- Network adapter troubleshooting
- TCP/IP configuration verification
- Network connectivity testing
- DNS resolution investigation
- Root cause identification
- Technical incident documentation

## Planned Implementation

Future phases of this project will focus on:

- Local user and group administration
- File and folder permissions
- Windows services troubleshooting
- Event Viewer and system log analysis
- PowerShell administration
- Additional simulated technical support incidents

## Project Status

This project is currently under active development.

The Windows workstation has been established, and the initial
network connectivity investigation has been performed.

Additional troubleshooting scenarios will be implemented
and documented as the project progresses.
