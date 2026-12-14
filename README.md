<p align="right"><a href="README.pt-br.md"><img src=".github/assets/lang-pt-off.svg" alt="Português" height="32"></a><a href="README.md"><img src=".github/assets/lang-en-on.svg" alt="English (current)" height="32"></a></p>

# Module 4 — Event Filter (WinForms)

Module 4 of a supervisory system that monitors electrical substations. It filters parameters dynamically and detects events in real time: it continuously receives current readings (IA, IB and IC) that the hardware sends over UDP at intervals as short as 10 ms, and applies user-defined rules to detect when events turn on and off. When a state changes, it builds a JSON report and sends it to the visual monitoring module within 500 ms of the detection.

**Stack:** C# · .NET · Windows Forms · UDP sockets · `System.Threading.Channels`

<p align="center">
  <img src="mod4.png" alt="Module 4 running" width="600"/>
</p>

## Overview

Module 4 is a **Windows Forms (.NET)** application that:
1. Receives readings over **UDP** on port **5002**.
2. Turns the samples into `CurrentMeasurement` objects.
3. Evaluates the rules configured for **IA**, **IB** and **IC**.
4. Raises an event when a condition is met.
5. Sends each event by **UDP unicast** to a destination set in the code.
6. Shows counters per IED and the last JSON sent.
7. Keeps the receive socket alive through idle periods and **rebinds automatically when the network changes** (Wi-Fi/VPN).

## Files

```
├─ Program.cs            # WinForms bootstrap (entry point)
├─ Form1.cs              # Core: RX/PROC/TX, rule engine, network resilience and UI integration
├─ Form1.Designer.cs     # UI layout (controls, timers, rules grid, counters list view)
└─ JsonMod3.cs           # Helper that builds the outgoing JSON payload
```

`Program.cs` creates and runs `Form1`; `Form1.cs` uses the controls from `Form1.Designer.cs` and calls `JsonMod3` to build each event as a string (for the UI) and as bytes (for sending).

## Interface

- **Grid** to list, enable, disable and remove rules.
- **ListView** with counters per IED.
- **Labels** with the total number of events and packets received per second.
- **Textbox** (`txtLog`) showing the last JSON sent.
- Updates run on timers so the UI never blocks.

## Configuration

At the top of `Form1.cs`:

```csharp
private const string mod3Ip   = "192.168.56.1";
private const int    mod3Port = 6001;
private static readonly IPEndPoint _mod3Endpoint =
    new IPEndPoint(IPAddress.Parse(mod3Ip), mod3Port);
```

`mod3Ip` and `mod3Port` set where events are sent, always by unicast.

## Main types

```csharp
public enum ComparisonOperator { Less, Equal, Greater }

public record CurrentMeasurement(DateTime Timestamp, string IedId, double IA, double IB, double IC);

public class RuleCondition
{
    public int Id;
    public string Parameter;             // "IA" | "IB" | "IC"
    public ComparisonOperator Operator;  // < | = | >
    public double Value;
    public bool Active;
    public bool Verify(CurrentMeasurement m); // compares the measured value with the rule
}
```

## Data flow

```
[UDP 5002] → RunReceiveLoopAsync → _receiveChannel ─┐
                                                    ├→ RunProcessingLoopAsync → EvaluateRulesWithTransitions
                                                    │                              │
                                                    │                              ├→ counter updates
                                                    │                              └→ TrySendEventToMod3
                                                    │                                         │
                                                    └──────────────────────────────────────────┴→ _sendChannel → RunSendLoopAsync → [UDP → mod3Ip:mod3Port]
```

## Threads and channels

- **RunReceiveLoopAsync** listens on `0.0.0.0:5002` with `UdpClient`, keeps the socket open while idle, recreates it after a real network error or a network change (`NetworkChange.NetworkAddressChanged`), and writes incoming messages to `_receiveChannel`.
- **RunProcessingLoopAsync** reads `_receiveChannel` about every 50 ms, parses JSON (`idDispositivo`, `id`, `IedId`, `IA/IB/IC`) or CSV (`IED,IA,IB,IC`), builds `CurrentMeasurement` objects, runs the rule engine and calls `FlushUiBatch(...)` to keep the UI responsive.
- **RunSendLoopAsync** reads bytes from `_sendChannel`, sends them with `UdpClient.SendAsync` to `_mod3Endpoint`, retries up to 3 times on failure, and logs the last JSON in the UI.

## Rule engine

- Rules live in `List<RuleCondition> _ruleList`, guarded by a `lock`.
- The previous state of each rule is kept to detect transitions.
- Trigger modes:
  - **Level**: an event for every sample that satisfies the rule.
  - **Edge**: an event only when the state changes (false→true or true→false).
- Counters are updated per IED and in total.

## Sending an event

`TrySendEventToMod3(rule, measurement, active)` builds the filter as text (e.g. `"IA > 100"`), uses `JsonMod3` to produce the string and the bytes, and publishes the bytes on `_sendChannel`.
