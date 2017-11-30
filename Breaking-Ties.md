# Tie Breaker
### 30.11.2017
Analyzing differences between LIAN implementations _[with-BT](https://github.com/PathPlanning/LIAN/tree/breakingties)_ and _[without-BT](https://github.com/PathPlanning/LIAN)_.

* Maps
    1. Moscow Maps 2.0
* Profiles
    1. anglelimit=20, distance=10, weight=2
    2. anglelimit=25, distance=10, weight=2
    3. anglelimit=30, distance=10, weight=2
* Execs
    1. LIAN.exe 2017-11-22
    2. LIAN_bt.exe 2017-11-27
* Tests per Map: 20
* Time Limit: 120
## Results

Adding Tie Breaker slows algorithm by 23 %, expands memory by 1% and shortens the path by 0.1%.

Full Analysis - _[BT-Analysis](https://github.com/nasoboleva/Lian-Experiments/blob/master/LianExperimentBT.ipynb)_.