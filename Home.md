<img src="https://raw.githubusercontent.com/STJudd109/ubnt-lunch/master/dev_clear.png" alt="Drawing" style="width: 300px;"/>

# QA-Automation

### The UT-QA-Automation framework is built to run on testbeds of Unifi devices and run performance/feature checking tests for:

>  Tagged FW 

>  Branches

>  Pull Requests

___
# Sections

- [**Getting started**](#getting-started)
- [New Tests](#new-tests)
- [Test Results]()
- [Jenkins](#adding-it-to-jenkins)
  - [Connecting tests]()
- [Test Bed Setup]()
- [Extra Tools]()


___
### Current Tests

  - [x] **Firmware Precheck** (ensures FW was built and that FW is in correct location)
  - [x] **AP FW Upgrade**
  - [x] **Switch FW Upgrade**
  - [x] **AP Client Connect**
  - [x] **AP MCAD Memory check** (checks for memory leaks)
  - [x] **AP DFS Radar check**

> Test descriptions: [HERE](https://docs.google.com/a/ubnt.com/document/d/1AX1M_rvwS_4yHP9wD8v-QhhpKPRkFMzVmeMyh3lJWRs/edit?usp=sharing)
___
### Tests Needed:
  - **VLAN test**
  - **RADIUS VLAN test**
  - **Throughput test** (with chanutil measurement right before test) on APs and switches)
  - **Rate Limit test**
  - **Voucher test**
  - **Casual Browse**
  - **Mobile roaming**
  - **Tagged Benchmarks**


> Feel free to work on these or make modifications to the scripts

___
# Getting started
 - Clone the QA-Auto repo and check out a new branch
 - `make deps` in the root folder
 - setup the config
- - `cp ./config/example-config.ini ./config/config.ini`
- edit the config to have the correct controller IP and user/password
---
# New Tests

- Copy the template_test.py 
- -  `cp template_test.py [test_name].py`


This New file you created is the file that host the main `test`
In here you will need to define test names, arguments, etc

```py
from tests.test import Test, Example
 
 class ExampleTest(Example):
     def __init__(self, site='default'):
         Test.__init__(self, site, test_name='ExampleTest')
         MemoryTest.__init__(self)
```

Then we are going to make a class in the `test.py` file
We will hold all of the functions/methods for the test login in here. that way we can reuse tools, and make it a little cleaner looking in the main directory.

Which looks like: 
```py
class Example(Test):
 def __init__(self):
    pass
    
```
___
# Adding it to Jenkins

You would modify a shell script in the jenkins/local/bin/ and add your test

```sh
#!/bin/bash

set -- $SSH_ORIGINAL_COMMAND
case "$1" in
        'scp'*)
                case "$4" in
                        'upgrade')
                                exec scp -fr ~/git/UniFi-QA-Automation/results_$4
                                ;;
                        'avocado')
                                exec scp -fr ~/avocado/job-results/latest
                                ;;
                        'junit')
                                exec scp -fr ~/junit/UniFi-QA-Automation/results_tests
                                ;;
                esac
                ;;
        'make')
                cd ~/git/UniFi-QA-Automation/
                rm -rf results_*
                shift
                PYTHONPATH=.:resources/ut2 exec python qa_tests.py -f $1 -r ut2
                ;;
        'precheck')
                cd ~/junit/UniFi-QA-Automation/
                rm -rf results_*
                shift
                exec ./venv/bin/python3 -m tests.firmware_precheck -f $1
                ;;
        'example')
                cd ~/junit/UniFi-QA-Automation/
                rm -rf results_*
                shift
                exec ./venv/bin/python3 -m tests.example_test -f $1
                ;;
```

Like the example entry above ^^


Then once you have it inputed into the shell script, we need to configure the Jenkins jobs to run the task

<!-- [![jenkins-home](https://raw.githubusercontent.com/STJudd109/ubnt-lunch/master/jenkins.png)]() -->

at this point its ideal to just clone one of the other projects and make your changes

<!-- [![jenkins-jobs](https://raw.githubusercontent.com/STJudd109/ubnt-lunch/master/jenkins-job.png)]()
[![jenkins-desc](https://raw.githubusercontent.com/STJudd109/ubnt-lunch/master/desc.png)]()
[![jenkins-config](https://raw.githubusercontent.com/STJudd109/ubnt-lunch/master/config.png)]() -->

___
  Install Requirements (non-make deps)
====
The scripts and modules in this repo need several public libraries and tools.
To install the needed items run these commands:
```sh
cd <repo_root>
./install_requirements.sh
```

___
  Setup Module Paths (python path)
===
To run the python scripts in this repo the root dirctory needs to be in the
PYTHONPATH to access the modules. The virtualenv also needs to be activated to
get access to downloaded libraries.

To add the path and activate venv run these commands:
```sh
cd <repo_root>
. set_path
```

# Testbeds/Builders

| Tests | Location | 
| ------ | ------ |
|UT | [Jenkins-SLC](http://slc-build-link.rad.ubnt.com/job/QA%20UT%20Tests/) |
|TPE | [Jenkins-TPE](http://tpe-build-link.rad.ubnt.com) |
|SJ | [Builder-SJ](http://sj-unifi-nas.rad.ubnt.com) |


