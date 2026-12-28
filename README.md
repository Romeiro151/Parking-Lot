# Park-IUL: Parking Management in Linux

A parking management system made to learn how **Linux** processes work and communicate. It was developed in three parts, first with **Bash** scripts and then with a client and a server in **C**.

Individual project of the *Operating Systems* course at ISCTE-IUL (2024/2025). The course provided the structure of the C programs.

## Contents

- [The three parts](#the-three-parts)
- [Current state](#current-state)
- [Part 1: Bash scripts](#part-1-bash-scripts)
- [Parts 2 and 3: client and server](#parts-2-and-3-client-and-server)
- [Input validation](#input-validation)
- [Running the project](#running-the-project)
- [What this project taught](#what-this-project-taught)

## The three parts

| Part | Technology | Goal |
| :--- | :--- | :--- |
| 1 | Bash, `awk`, `sed`, `grep`, `cron` | Register vehicles, archive old records and create reports |
| 2 | C, named pipes, signals | Client and server, with one process for each vehicle |
| 3 | C, message queues, shared memory, semaphores | The same system with other forms of communication |

## Current state

This is a learning project:

- **Part 1** registers entries and exits, and archives finished records. Two of the seven planned reports are done.
- **Part 2** works from entry to exit. The server receives the request, checks the data, reserves a place, writes the log and answers the client.
- **Part 3** does the same with message queues, shared memory and semaphores. It also sends the current price to the client every minute.

Part 3 reads the price from an external program of the course, called FACE, which is not included in this repository.

## Part 1: Bash scripts

| Script | What it does |
| :--- | :--- |
| `menu.sh` | Menu that starts the other scripts |
| `regista_passagem.sh` | Validates and registers the entry or exit of a vehicle |
| `manutencao.sh` | Checks the records, and moves the finished ones to a monthly file with the parking time |
| `stats.sh` | Creates an HTML page with the vehicles that are still parked and a list of drivers |
| `cron.def` | Runs the maintenance automatically, twice on each weekday |

## Parts 2 and 3: client and server

The design of part 3:

```mermaid
flowchart LR
    C[Client] -->|request| Q[Message queue]
    Q --> S[Server]
    S -->|creates| D[Dedicated server for each vehicle]
    D -->|answer| Q
    D --> M[(Shared memory: parking places)]
    D --> L[(Log file)]
```

| Mechanism | Purpose |
| :--- | :--- |
| `fork` | Creates one dedicated server for each vehicle, so that the main server can continue to receive requests |
| Signals | Stop the programs, detect when a process ends and limit the waiting time of the client |
| Named pipe (part 2) | Sends requests from the client to the server |
| Message queue (part 3) | Sends requests and answers |
| Shared memory (part 3) | Keeps the parking places available to all processes |
| Semaphores (part 3) | Count the free places, and stop two processes from changing the same data at the same time |

## Input validation

The code checks the data before using it:

- **Licence plate:** in part 1, it must follow the format of its country.
- **Country and vehicle type:** only the expected values are accepted.
- **Driver:** must be a user of the system, according to the `passwd` file.
- **Records:** a vehicle cannot enter twice or leave without entering.

## Running the project

The project was made for the Linux server of the course. It uses the helper files `so_utils.sh` and `so_utils.h`, which are not included in this repository. Part 1 also needs `paises.txt`, with the licence plate rules, and `_etc_passwd`, with the list of users.

With these files, part 1 starts with `./menu.sh`. The C programs are compiled with `gcc`:

```bash
gcc -o servidor servidor.c
gcc -o cliente cliente.c
./servidor 10
```

The number is the capacity of the parking.

## What this project taught

- How to automate tasks and process text files with Bash.
- How processes are created, communicate and finish in Linux.
- Why shared data needs protection when several processes use it.
- Why all input must be checked before it is used.
