# Process Management Simulator

A Java-based simulator of process management in a single-task operating system, developed collaboratively as part of the Programming II course at Universidad de Montevideo.

The project focuses on object-oriented programming, data structure selection, algorithmic efficiency and priority-based process scheduling.

## Features

- Loading, processing and validation of user and process data from CSV files.
- Priority calculation based on process events and user types.
- Priority-based process scheduling.
- Process lifecycle and state management.
- Process completion with three possible outcomes: OK, ERROR and TERMINATED.
- Process monitoring and filtering by user ID or process ID.
- Timestamped event logging and execution history.
- Limited in-memory storage of finished processes.
- Custom exception handling and input validation.

## Data Structures and Design

The system integrates fundamental data structures selected according to the requirements of each operation:

| Data Structure | Application |
|---|---|
| Queue | Storage of newly loaded processes. |
| Max heap | Priority-based scheduling of pending processes. |
| Stack | Storage of recently finished processes. |
| Hash table | Efficient user and process lookup by ID. |
| Linked list | Storage of process events and associated instructions. |

The selection of data structures was based on time complexity, memory efficiency and the specific requirements of each operation.

Recursive algorithms were also implemented to retrieve process information without introducing additional data structures to store query results.

## Process Lifecycle

```mermaid
flowchart LR
    A[NEW] --> B[PENDING]
    B --> C[RUNNING]
    C --> D[FINISHED]
```

Processes are loaded from CSV files, assigned a priority, scheduled for execution and completed according to their termination status.

Only one process can be running at a time, simulating a single-task operating system.

## Technologies

- Java 21
- Maven
- JUnit 5
- Lombok
- Git & GitHub

## Getting Started

### Requirements

- Java Development Kit (JDK) 21
- Apache Maven

### Installation and Execution

```bash
git clone https://github.com/l-garese/process-management-simulator.git
cd process-management-simulator/obligatorio2026
mvn compile
java -cp target/classes uy.edu.um.Main
```

### Available Commands

| Command | Description |
|---|---|
| `pload -p process.csv -u users.csv` | Load process and user data. |
| `pprepare` | Calculate priorities and prepare processes. |
| `pexecute` | Execute the highest-priority pending process. |
| `pfinish OK` | Complete the running process successfully. |
| `pfinish ERROR` | Complete the running process with an error. |
| `pfinish TERM [UID]` | Forcibly terminate the running process. |
| `pstatus` | Display the current process status. |
| `pstatus -verbose` | Display detailed process information. |
| `pstatus -u [UID]` | Filter processes by user. |
| `pstatus -p [PID]` | Display information about a specific process. |
| `help` | Display available commands. |
| `exit` | Exit the simulator. |

## Testing

Unit tests were developed using JUnit 5 to validate process management functionality and data structure operations, including normal execution and exceptional cases.

To run the test suite:

```bash
mvn test
```

## Technical Documentation

A technical report was developed alongside the implementation, including:

- UML class diagram describing the system architecture and entity relationships.
- Analysis and justification of the selected data structures.
- Explanation of design and implementation decisions.
- Time complexity analysis of each process management operation.

## Academic Context

Developed as a collaborative academic project for the Programming II course at Universidad de Montevideo, 2026.

The course provided a command manager, a process manager interface and a library of abstract data types.

The development work focused on system design, implementation of process management logic, data processing, algorithm design, data structure selection, unit testing and technical documentation.
