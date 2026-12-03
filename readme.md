# BCI System


## Function
~~~text
1、Person info
2、Stimulus Preview(SSVEP、PD-SSVEP、MI)
3、Data collection
4、Algorithm analysis(CCA)
5、Correct and Realtime
~~~


## Environment
```bash
pip install psychopy 
pip install pylsl 
pip install numpy 
pip install scipy 
pip install scikit-learn 
pip install screeninfo 
pip install opencv-python 
pip install websockets 
pip install aiohttp 
pip install flask
```


## EEG info
~~~
fs:250HZ
SSVEP-channel:{P3、Pz、P4、O1、O2}

~~~


## Apply 
```bash
python APP_.py

python Server-game/server.py
python Server-webtest/server.py
```


## Data struct
```text
Sub-XX/
├── +.npy 
├── up.npy
├── down.npy
├── left.npy 
├── right.npy 
├── events.csv  
├── person_info.json     
└── realtime/  
```
