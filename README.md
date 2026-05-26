# Robot Process Automation Tool
Automated configuration generator for K2Util v30.003 and Robot Simulator integration.

## Project Overview
This software automates the generation of `Joint Data` and `Model Config Data` files required for creating `ProcessData.xml` and `ModelConfig.xml`. [cite_start]It streamlines the workflow for robot movement and visual representation within the simulator environment[cite: 12, 13].

## Problem Statement
[cite_start]Previously, generating configuration files required manual intervention[cite: 17]. This resulted in:
* [cite_start]**Time Inefficiency**: Manual command execution for every port movement[cite: 20].
* [cite_start]**Human Error**: Increased risk of inaccuracies during manual data entry[cite: 21].
* [cite_start]**Verification Overhead**: The process required constant manual verification to ensure data integrity[cite: 22].

## Solution
[cite_start]The application interfaces with the K2Util v30.003 software and Robot Simulator via TCP/IP communication[cite: 15, 27]. [cite_start]By automating the command sequence, it eliminates the need for manual trigger-and-retrieve steps[cite: 28].

## Key Features
* [cite_start]**Automated Generation**: Automatic creation of JointData and ModelConfig files[cite: 32, 35].
* [cite_start]**Manual Overrides**: Options for manual generation and existing file utilization[cite: 33, 34, 36].
* [cite_start]**Configuration Control**: Ability to set tool modes, adjust robot speed, and save/load system configurations[cite: 37, 38, 39, 40].

## Benefits
* [cite_start]Significantly reduced cycle time for process setup[cite: 42].
* [cite_start]Eliminated human error, removing the need for manual verification steps[cite: 43, 44].
