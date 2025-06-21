# `incident_detector`

Author: Victoria López Hernández

<p>
    <img src="https://github.com/user-attachments/assets/c3cb52b1-3329-4030-a0ef-7a89a250123f" width=550 height=300>
    <img src="https://github.com/user-attachments/assets/356adc80-e9db-4fa5-9d47-12eba6a3773a" width=550 >
</p>

The application `incident_detector` detects potential attacks based on the database entries from the logs.

Crucial parts of the application are the `services` folder and the `tests.py` file, directly connected to the `tests_log` folder.

## `services`

The functions inside the separated files in the services folder, can be categorized into two types: attack related functions and helper functions. The attack related functions are stored in their corresponding file, while the helper functions can be found in two files: `detection.py` and `utils.py`. The attack related functions' files can be seen as modules.

### Helper functions

Most of helper functions are responsible for getting, comparing and updating the configuration.
The two most relevant helper functions are located in `detection.py`, named as `update_config` and `detect_incidents`.

#### `update_config`

The function `update_config` checks whether changes on the configurations have been made and modify it if that is the case.

If changes have been made, the new configuration is saved, old attack records are deleted and the database entries are re-evaluated. To perform the re-evaluation, `update_config` calls the function `detect_incidents` and passes the new configuration as well as the attacks, for which new parameters have been defined.

> [!NOTE]
> For the sake of simplicity, several details were left out from this description. To have a deeper look into every step, please dive into the source code.
> The function `update_config` is also called in the file `config.py`, which is located in `views` folder, corresponding to the application `log_processor`. It means that `update_config` connects both applications, `log_processor` and `incident_detector`.

#### `detect_incidents`

This function calls the attack related functions and formats their returned values.

It first check whether it received any parameters, i.e. a modified configuration and an attack to be re-evaluated. If it did not, `detect_incidents` calls all the attack related functions using the existent configuration. Once called an attack related function, `detect_incidents` gets the returned dictionary. After having called all the attack related functions, this helper function formats all the returned values and passes them to the function that called it.

> [!NOTE]
> `detect_incidents` is called by the functions `update_config` (in the `incident_detector` application) and by the function `process_log_file` (in the application `log_processor`). It means that the function `detect_incidents` also link both applications, `log_processor` and `incident_detector`.

### Attack related functions

Attack related functions are functions that detect possible attacks based on the entries in database and create an incident entry in the database, once an attack is found.

This (first) version of the application, can detect 5 different types of attacks, which are: brute-force, unauthorized config changes, DoS, DDoS and concurrent logins. Attack-related functions are stored in their individual modules.

> [!NOTE]
> Before creating an incident, it's always checked whether that incident already exists or not.

#### `bruteforce.py`

This file contains the logic to detect possible brute-force attacks. The function is called `detect_bruteforce`.

As first step, all the `UserLogin` entries are extracted from the database and sorted by a tuple with the values username and IP address. The amount of entries with the same tuple is compared to the minimum amount (`BRUTE_FORCE_ATTEMPT_THRESHOLD`) of login tries, to be considered a potential attack.

Following, a time window, understood as a time interval to integrate existing login attempts, is defined.

> [!NOTE]
> The length of the time window is set by the parameter `BRUTEFORCE_TIME_DELTA`. Therefore, it's adjustable in the configuration.

Secondly, the function iterates over all the login attempts with a specific tuple (username and IP address) within the time window. If a minimum amount of tries (`BRUTE_FORCE_ATTEMPT_THRESHOLD`) is reached, those tries are understood as a brute force attack, and an incident is created.

Finally, either the limits of the time window are shifted in time and further login tries from the same tuple are closely analyzed, or the next tuple is taken.

#### `dos.py`

This file contains the logic to detect possible Denial of Service (DoS) attacks. The function is called `detect_dos_attack`.

It proceeds with a similar logic as that inside `bruteforce.py`, working with a sorting tuple, having a time window, counting the recorded entries within that time window, and generating an incident in the corresponding case. Nevertheless, it has two particular features, which are:

(1) The extracted database entries. `detect_dos_attack` extracts the `NetfilterPackets` entries.

(2) The sorting tuple. The tuple used in `detect_dos_attack` is formed by the source IP address, the destination IP address and the protocol.


#### `ddos.py`

This file contains the logic to detect possible Distributed Denial of Service (DDoS) attacks. The function is called `detect_ddos_attack`.

Its procedure is identical to the logic of `detect_dos_attack`, therefore similar to that of `detect_bruteforce`. The single difference regarding `detect_dos_attack` is in the sorting tuple. In `detect_ddos_attack` the sorting tuple only contains the destination IP address and the used protocol.

#### `critical_config.py`

This file contains the logic to detect possible unauthorized critical changes. The function is called `detect_critical_config_change`.

Initially, all the `UsysConfig` entries are taken from the database. Following, performing an iterative process over all of them, the recorded changes are checked, to identify whether they were defined as critical or not.

Secondly, if a critical configuration change is found, the prior successful login-event is looked for inside `UserLogin`. The username and the timestamp are the criteria used during the searching of the desired login-event.
If a login that matches the search criteria is found, the IP address is extracted and used in the creation of the incident.

Afterwards, the function continues iterating over the recorded critical configuration changes.

> [!NOTE]
> Configuration changes categorized as critical are defined at the top of the file and stored in a constant.

#### `concurrent_login.py`

This file contains the logic to detect possible concurrent logins. The function is called `detect_concurrent_logins`.

Firstly, all the successful `UserLogin` entries are taken form the database. By iterating over them, fields username and terminal are stored in a dictionary. In each iteration, the function checks whether the username is already stored into the dictionary. If two logging events with the username are found, a searching for a logout, with the first login's terminal value and with a timestamp prior the second login, is performed.

If no logout is found, the second login is seen as a concurrent login and an incident is generated.

> [!NOTE]
> For the incident creation, the information of the second login is used.

As a result, the information of the second login replaces the stored information of the first login, and the function continues iterating.

## `tests.py`

The file `tests.py` contains all the tests performed to evaluate the accuracy of every attack-related function. Each test has a corresponding log file (manually generated), which simulates a real log, and are found in `tests_log` folder. Test were designed to cover the most common attacks strategies.


> [!NOTE]
> Unlike the functions in `log_processor`, that make entries in the real database, tests are restricted to work with their own database. Therefore, the test are performed in an isolated environment, by copying the functions to generate the entries in the test's database, just like in the real database.


## Further development areas

### Parallelization

The larger the log files, the more computation time is required. Therefore, parallelization of the code would implies an increase in its effectiveness.
Explicit parallelization methods or data-parallelization techniques are suggested to implement the following basic workflow.
The master node slices the initial log in smaller pieces and distribute it among several CPUs (nodes) to balance the load.
Each slave node would run the whole program, creating and accessing its own database and sharing with the master node the identified incidents.
The master node gather all the identified incidents and elaborates the report on the current system threats.


### Logic optimization
Several test have failed. It is suggested the improvement of the logic behind the used functions.