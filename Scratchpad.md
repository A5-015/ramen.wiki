## How to update the submodules?
- `git submodule --init` (only required first time cloning the repo)
- `git pull --recurse-submodules`
- `git submodule update --remote --recursive`

`git checkout b36cc818db89430b7564d1c56a668937f6dae6ec`

## Logo
- https://www.flaticon.com/free-icon/noodles_1046850

## Possibly useful links
### More papers
- [A random broadcast consensus synchronization algorithm for large scale wireless mesh networks](https://ieeexplore.ieee.org/document/6214032)
- [Enhanced IEEE 802.11 Power Saving for Multi-Hop Toy-to-Toy Communication](https://github.com/sics-iot/calipso/tree/master/contiki80211) 
- https://techjury.net/blog/how-many-iot-devices-are-there/

### Documentation related
- https://embeddedinventor.com/guide-to-configure-doxygen-to-document-c-source-code-for-beginners/

### Raft related
- https://github.com/logcabin/logcabin
- https://raft.github.io/
- http://thesecretlivesofdata.com/raft/

### ESP chip/Arduino related
- [Getting Started with ESP-NOW (ESP32 with Arduino IDE)](https://randomnerdtutorials.com/esp-now-esp32-arduino-ide/)
- ESP8266 pinout:

![](https://lastminuteengineers.com/wp-content/uploads/arduino/ESP-12E-Development-Board-ESP8266-NodeMCU-Pinout.png)

### GitHub features related
- https://docs.github.com/en/github/managing-your-work-on-github/about-milestones

### PlatformIO installation (vscode)
- https://docs.platformio.org/en/latest/integration/ide/vscode.html#quick-start

### Set Election Alarm Old (Nice Task Scheduler Example)
```
void _server::setElectionAlarm() {
  // Create a new election alarm task for the scheduler
  _task_election_ptr =
      new Task(TASK_ELECTION_INTERVAL * TASK_MILLISECOND, TASK_FOREVER, [&] {
        // Check if there are nodes in the network
        bool isAloneNode = (_mesh.getNodeList(false).size() == 0);

        // Timeout if in follower mode or alone in the network
        if(this->_state == 0 || isAloneNode) {
          // Start a new election if the coin is flipped true or the maximum
          // number of skips reached
          if((this->_mesh.getNodeTime() % 2) ||
             (_task_election_skipped_coin_flips >
              TASK_ELECTION_MAXIMUM_SKIPPED_COIN_FLIPS)) {
            // Reset the flips
            this->_task_election_skipped_coin_flips = 0;

            // If coin toss results in 1, start a new election
            // In this way, we randomize the election duration without worrying
            // about timer overflow
            startNewElection();

          } else {
            this->_task_election_skipped_coin_flips += 1;
          }
        }
      });

  // Add the alarm to scheduler and enable it
  this->_scheduler.addTask(*_task_election_ptr);
  _task_election_ptr->enable();

  this->_logger(DEBUG, "Set the election timer\n");
};
```