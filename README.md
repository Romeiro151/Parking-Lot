# Park-IUL: Concurrent Parking Management System

This project is a multi-process parking management system built for Linux environments. It demonstrates core Operating Systems principles, including process synchronization, memory management, and robust system administration, which are foundational for secure software development.

## System Architecture

The project relies on a robust Client-Server architecture utilizing C and IPC mechanisms alongside Bash scripting for system automation:

* **Process Management:** A main server orchestrates the system by forking dedicated child processes (`Servidores Dedicados`) to handle incoming client requests concurrently.
* **Inter-Process Communication (IPC):** Client and server processes communicate asynchronously via Message Queues, while a Shared Memory segment acts as the central parking database.
* **Concurrency Control:** Semaphores are implemented as Mutexes to manage critical sections, ensuring thread-safe access to the Shared Memory and log files, effectively preventing race conditions.

## Automation and Data Processing

To complement the core C application, several Bash scripts manage system maintenance and data analytics:

* **Input Validation:** The `regista_passagem.sh` script rigorously validates user inputs—such as license plate formats, country codes, and user identities—before processing entries or exits.
* **Automated Maintenance:** Scheduled via `cron`, the `manutencao.sh` script runs background jobs to archive completed parking records and calculate duration times.
* **Data Analytics:** The `stats.sh` script parses system logs using standard Unix tools (`awk`, `sed`, `grep`) to generate formatted HTML statistical reports.
* **Centralized Interface:** A user-friendly interactive menu (`menu.sh`) centralizes the execution of all subsystem tasks.
