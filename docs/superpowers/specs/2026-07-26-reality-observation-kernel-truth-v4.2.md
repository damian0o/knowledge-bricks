# Reality Observation and Kernel Truth Layer (v4.2) — source text

> Process artifact, not part of the OKF bundle. This is the engineering spec that surfaced the
> [Testimony ↔ Observation tension](/philosophy/tensions/testimony-observation.md) axis
> (see `log.md`, 2026-07-25). Preserved verbatim below for provenance; filed 2026-07-26.

---

```
==================================================
VERSION 4.2
REALITY OBSERVATION AND KERNEL TRUTH LAYER
==================================================


PURPOSE

The platform must maintain a synchronized representation of reality.

User actions cannot be trusted as the source of truth.

Examples:

User says:
"I fixed the configuration."

Reality:
The file was changed incorrectly.

User says:
"I stopped the process."

Reality:
Another background process continues running.

Therefore:

The World State Engine must receive events directly from the execution environment.


==================================================
CORE PRINCIPLE
==================================================


Application logs are not enough.

LLM feedback is not enough.

Terminal history is not enough.


The only trusted source is:

Observed system behavior.


Architecture:


USER ACTION

    |
    v

Linux Kernel

    |
    v

Kernel Observation Layer

    |
    v

Event Stream

    |
    v

World State Engine

    |
    v

AI Reasoning Layer



The AI reasons about reality.

It does not define reality.


==================================================
KERNEL OBSERVATION ARCHITECTURE
==================================================


Topology:


+------------------------------------------------+
| USER SANDBOX                                   |
|                                                |
| Terminal                                       |
| bash/zsh                                       |
| Applications                                   |
| Background Processes                           |
+------------------------------------------------+

                    |
                    |
              System Calls

                    |
                    v


+------------------------------------------------+
| GUEST KERNEL                                   |
|                                                |
| eBPF Programs                                  |
|                                                |
| Tracepoints                                    |
| kprobes                                       |
+------------------------------------------------+

                    |
                    |

          BPF Ring Buffer

                    |
                    v


+------------------------------------------------+
| OBSERVER DAEMON                                |
|                                                |
| Rust / Go                                      |
|                                                |
| - Read events                                  |
| - Normalize data                               |
| - Enrich context                               |
| - Deduplicate                                  |
| - Compress                                     |
+------------------------------------------------+

                    |
                    |

              gRPC / TLS

                    |
                    v


+------------------------------------------------+
| WORLD STATE ENGINE                             |
|                                                |
| Event Store                                    |
| State Projection                               |
| Knowledge Graph                                |
+------------------------------------------------+


==================================================
IMPLEMENTATION MODEL
==================================================


Sandbox:

Production:

Firecracker MicroVM


Development:

Docker containers


Reason:

The observer requires access to kernel-level events.

Security requires isolation.


==================================================
EBPF OBSERVER ENGINE
==================================================


Technology:

- eBPF
- libbpf
- CO-RE
- Rust/Go userspace daemon


Design goals:

- low overhead
- asynchronous
- invisible to user
- tamper resistant
- event based


==================================================
OBSERVATION TARGETS
==================================================


Do NOT capture everything.

Kernel produces enormous noise.

Observe only learning-relevant state changes.



--------------------------------------------------
PROCESS EVENTS
--------------------------------------------------


Hooks:

sys_enter_execve

sys_exit_execve


Capture:

- command execution
- binary path
- parent process
- child process
- exit status


World entities:

Process
CommandHistory


Example:

User:

bash:

python attack.py


Event:

PROCESS_STARTED


--------------------------------------------------
FILESYSTEM EVENTS
--------------------------------------------------


Hooks:


openat

unlinkat

vfs_write


Capture:

- file creation
- modification
- deletion


Important paths:

/etc/

/var/log/

/home/

/usr/bin/


World entities:

File
Configuration
SystemState



Example:


chmod 777 /etc/shadow


Creates:

FILE_PERMISSION_CHANGED


--------------------------------------------------
SECURITY EVENTS
--------------------------------------------------


Hooks:


fchmodat

fchownat


Capture:

- permissions
- ownership
- privilege changes


World entities:

Permissions
UserPrivileges



--------------------------------------------------
NETWORK EVENTS
--------------------------------------------------


Hooks:


connect

accept

bind


Capture:

- outgoing connections
- listening ports
- socket state


World entities:

NetworkInterface
Connection
Service


Example:


curl attacker.com


Creates:

NETWORK_CONNECTION_CREATED


==================================================
EVENT PROCESSING PIPELINE
==================================================


Raw Kernel Event


        |
        v


Normalization


Convert:


task_struct

sockaddr

kernel structs


into:


domain event


        |
        v


Context Enrichment


Add:


session_id

player_id

mission_id

environment_id


        |
        v


Compression


        |
        v


Event Store



==================================================
EVENT COMPRESSION STRATEGY
==================================================


Problem:

A learner can generate thousands of events.


Example:


while true:
    cat file


Could create:

millions of read events.


Solution:


Three levels:


--------------------------------------------------
RAW EVENTS
--------------------------------------------------

Stored temporarily.


Used for:

forensics


--------------------------------------------------
SEMANTIC EVENTS
--------------------------------------------------


Example:

Instead of:


5000 read syscalls


Create:


"User inspected authentication logs."


--------------------------------------------------
LEARNING EVENTS
--------------------------------------------------


Example:


"User investigated authentication failure."


Used by:

Teacher Agent


==================================================
EVENT SCHEMA
==================================================


Example:


{
 "event_id":
 "evt_8f39a01c",

 "timestamp":
 "2026-07-23T20:09:40Z",

 "session_id":
 "mission_02_user992",

 "source":
 "KERNEL_EBPF_OBSERVER",

 "entity_type":
 "FILE_SYSTEM",

 "entity_id":
 "/etc/kafka/server.properties",

 "category":
 "MUTATION",

 "payload":
 {

   "action":
   "FILE_MODIFIED",

   "process":
   {
     "pid":4821,
     "parent":1022,
     "binary":"vim"
   },

   "user":
   "student",

   "permissions":
   "0644"
 }
}


==================================================
WORLD STATE PROJECTION
==================================================


Events create state.


Example:


Event:


FILE_PERMISSION_CHANGED


        |

        v


World State:


/etc/shadow


before:

600


after:

777


AI now knows:


Fact:

"The file permission changed."


Inference:

"Security risk increased."


Hypothesis:

"The user attempted privilege escalation."


==================================================
AI INTEGRATION
==================================================


Agents query:

NOT:

terminal history


BUT:


World State API


Example:


Teacher Agent asks:


"What happened during this mission?"


World Query returns:


Facts:

- nginx stopped
- configuration modified
- firewall changed


Then AI reasons.


==================================================
ANTI-CHEATING / TRUST MODEL
==================================================


The observer prevents:


- fake completion
- hidden processes
- unauthorized changes
- inconsistent explanations


The learner can experiment freely.

The system always knows what happened.


==================================================
FINAL ARCHITECTURAL PRINCIPLE
==================================================


A trustworthy AI learning universe requires:


LLM:
Creates meaning.


World Engine:
Maintains truth.


Kernel Observer:
Maintains reality connection.


Event Store:
Maintains history.


Simulation:
Provides safe experimentation.


Together:


REALITY
   |
OBSERVATION
   |
STATE
   |
REASONING
   |
LEARNING
```
