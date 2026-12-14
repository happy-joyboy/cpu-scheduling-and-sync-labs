# OS CPU Scheduling & Process Synchronization Simulators

Clean, zero-boilerplate Python notebooks simulating core Operating Systems concepts from **Silberschatz et al. (*Operating System Concepts*, Chapters 5 & 6)**—covering CPU scheduling algorithms, mutex locks, counting semaphores, and preemptive priority inheritance.

---

## Repository Structure

| Notebook | OS Chapters | Description |
| :--- | :--- | :--- |
| `Project1_CPU_Scheduling_Clean.ipynb` | **Ch. 5** | Simulates **FCFS**, **SJF (Non-Preemptive)**, **Priority (Non-Preemptive)**, and **Round Robin** with Gantt spans, Finish Time, Turnaround Time, and Waiting Time metrics. |
| `Project2_Process_Sync_Clean.ipynb` | **Ch. 6** | Demonstrates **Race Conditions vs. Mutex Locks** (`threading.Lock`) and the **Bounded-Buffer (Producer–Consumer)** problem using counting semaphores (`threading.Semaphore`). |
| `Project3_Combined_Kernel_Capstone_Final.ipynb` | **Ch. 5 + Ch. 6** | Unified tick-by-tick kernel simulator showing how **Preemptive Priority Scheduling** interacts with **Mutex Locks**, contrasting **Priority Inversion** against **Priority Inheritance** via a deterministic trace table and interactive `ipywidgets` Gantt plots. |
| `OS_Ch5_Ch6_Simplified_Reference.ipynb` | **Ch. 5 & Ch. 6** | Compact ~45-line single-cell cheat sheet covering FCFS, Round Robin, Mutex, and Semaphore side by side. |

---

## Key Concepts Demonstrated

### 1. CPU Scheduling (`Project 1`)
* **First-Come, First-Served (FCFS):** Non-preemptive arrival-order execution.
* **Shortest-Job-First (SJF):** Non-preemptive selection by minimum CPU burst time.
* **Priority Scheduling:** Non-preemptive selection by lowest priority integer (`1` = highest priority).
* **Round Robin (RR):** Preemptive time-sliced execution using a FIFO `collections.deque` ready queue.

### 2. Process Synchronization (`Project 2`)
* **Critical Section & Mutual Exclusion:** Contrasts lost updates across unsynchronized threads against atomic increments protected by `threading.Lock()`.
* **Bounded-Buffer Synchronization:** Coordinates concurrent producers and consumers over a fixed-capacity buffer using two counting semaphores (`empty`, `full`) and a binary mutex.

### 3. Combined Kernel Simulation: Priority Inversion & Inheritance (`Project 3`)
Models a 3-task workload (`Low_T1` at Priority 3, `High_T2` at Priority 1, and `Med_T3` at Priority 2) sharing a single CPU and a mutex-protected resource (`"DB"`):
* **Without Priority Inheritance:** `Low_T1` acquires `"DB"`, `High_T2` blocks waiting on `"DB"`, and CPU-bound `Med_T3` preempts `Low_T1`—causing **Priority Inversion** (`High_T2` stalls for 5 ticks).
* **With Priority Inheritance:** `Low_T1` temporarily inherits `High_T2`'s priority (`P1*`) while holding `"DB"`, preventing preemption by `Med_T3`, releasing `"DB"` early, and reducing `High_T2` blocking to 2 ticks.

---

## Getting Started

### Run in Google Colab
Upload any `.ipynb` file to Google Colab or open it directly via Colab's GitHub loader (`File -> Open notebook -> GitHub`).

### Run Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/os-scheduling-sync-simulators.git
   cd os-scheduling-sync-simulators
