**I have a desktop running Ubuntu in my home, I want to access its' 9090 port from my office laptop(running macOS)**

Follow this guide:

1. Get an aws EC2 to run ztm-hub. I use a t2-micro EC2. It's public IP is 52.53.170.7
2. Get the latest ztm and pipy from GitHub:
~~~
admin@ip-172-31-15-74:~$ wget https://pipy-oss-1255617643.cos-website.ap-beijing.myqcloud.com/repo/pipy-nightly/x86_64/binary/pipy-nightly-202404270730-generic_linux-x86_64.tar.gz
admin@ip-172-31-15-74:~$ tar xzvf pipy-nightly-202404270730-generic_linux-x86_64.tar.gz
admin@ip-172-31-15-74:~$ mkdir ~/bin
admin@ip-172-31-15-74:~$ cp usr/local/bin/pipy ~/bin/
~~~

Then ssh logout and login again, so that pipy is ready in PATH:
~~~
admin@ip-172-31-15-74:~$ exit
logout
Connection to 52.53.170.7 closed.
caishu@caishu-macair4 ~ % ssh -i .ssh/us-ca.pem admin@52.53.170.7
Linux ip-172-31-15-74 6.1.0-13-cloud-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.55-1 (2023-09-29) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Sun Apr 28 06:06:08 2024 from 60.21.107.170
admin@ip-172-31-15-74:~$ which pipy
/home/admin/bin/pipy
admin@ip-172-31-15-74:~$ pipy -v
Version     : nightly-202404270730
Commit      : dc2298d2dd5b6f5bc24b37cc71e528a8e8657a87
Commit Date : Sat, 27 Apr 2024 15:30:10 +0800
Host        : Linux-5.15.0-1061-azure x86_64
OpenSSL     : OpenSSL 3.2.0 23 Nov 2023
Builtin GUI : No
Samples     : No
~~~

Get ztm from GitHub and unzip it:
~~~
admin@ip-172-31-15-74:~$ wget -O ztm.zip https://codeload.github.com/flomesh-io/ztm/zip/refs/heads/main
admin@ip-172-31-15-74:~$ unzip ztm.zip
~~~

3. On EC2, start ztm-ca (ztm has a builtin ca service for ca&cert management, you can use commerical ca management tools if necessary):
~~~
admin@ip-172-31-15-74:~$ pipy ztm-main/ca/main.js
2024-04-28 14:38:02.269 [INF] [listener] Listening on TCP port 9999 at 0.0.0.0
2024-04-28 14:38:02.270 [INF] [worker] Thread 0 started
~~~ 

4. On EC2, start ztm-hub(pay attention to the `--name`, it's public IP of this EC2):
~~~
admin@ip-172-31-15-74:~$ pipy ztm-main/hub/main.js --skip-unknown-arguments --name=52.53.170.7:8888
2024-04-28 14:48:18.615 [INF] [worker] Thread 0 started
==============
CA certificate
==============
-----BEGIN CERTIFICATE-----
MIICoTCCAYkCFCdOGkhKqO7ZpAR3/8dgyIAZ89mLMA0GCSqGSIb3DQEBCwUAMA0x
CzAJBgNVBAMMAmNhMB4XDTI0MDQyODE0MzgwMloXDTI1MDQyODE0MzgwMlowDTEL
MAkGA1UEAwwCY2EwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQCeqgZt
4tlY0hqwEWUO2UWoq/u5uO73TCRCjE/KDtHcOK0WKys9R+SpiQvu+k6WDS5bI1Ri
aT3rIui1W3OceFWDSFhz/gmuCtoBhk32iOqXIF2eVdeTwG8uMmvLi5iOwyYOKQ9j
8Idla+aT5W9FOznjy/Br/2RJTrrCZBjSAGkPn5wi+XxBrJTOnctyGKE/clQcdlsN
8uRKur2LepAfxgIPts6msRQsktSyTMMgGVYYSgWT9iwc2qRSXZpmKyZdy6izFgIP
6dHtKo7ewLNPTN2ForSWSmoPuHhcYltZIz56zcDnO9r4R8pNvdIE2230nGvbWRbX
DrQvQSnG+SHcC47FAgMBAAEwDQYJKoZIhvcNAQELBQADggEBAFCEecdesV8CGiJo
3tMNsnyq/XY6UnqV4fxF7/C1/4nzDup9amrM09DMJ1ZizL2dXEO2nQKuNx7QNJoT
J1gPM0MvmDrso3k7xdjf6s5cYWbEezJEB2PHkcY/Z/ujCn7ZtUhoWyMM1qbVFMvS
wb0OfX7uE40U//2L2t0laYmZXjZoEFQEAc28+wy460HkMXS2y/Lwjoa/ik0GMZ+K
IT5K9CRjO9Jrfb0jLEdXUqC2kTt6VRC5onT7uGm+yzfJDD5Q0zTzQGX92Fhge0hT
0eAzQNxV48xuB1jbYzgaATwKl8hmmON5rDv3v3qx3sQeW4rgj9qCed1vwk4amYzW
Vo9wBzs=
-----END CERTIFICATE-----

===============
Hub certificate
===============
-----BEGIN CERTIFICATE-----
MIICoDCCAYgCFEkWtO+0psCcaTiQOMz+3WtsBp/pMA0GCSqGSIb3DQEBCwUAMA0x
CzAJBgNVBAMMAmNhMB4XDTI0MDQyODE0NDgxOFoXDTI1MDQyODE0NDgxOFowDDEK
MAgGA1UEAwwBMDCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBALb7bhnZ
lA566uGtmH0wnLtAFUFrGraTU3uprlcBElvKBZ16NO9LXCKjX8ui1wGwzsc1E15X
u+GL9nvXrecdx4QUDlIwKUITrUZDX3OcMUnn5WU/W1NS1AOUVZUF+omtLTfNcNOC
dEbymmufH4lJ8Sb2GhWWIWek43Xif+PMggwrMbLzeyigaUuo2LcKvd5FT9jxX7i8
+LeLMdwH5ESIC6M2u/r5Vu1NuQOvMoDlMxKUby/l1e33RiIX8ay6APFlidUYGMCE
7DSRB8wT57QQW6cgzwFDuu8POObSqsBAS5aYPciI4+vTaOhgxEbTeYp9n2Pg03Je
2BkNiXIHkIHfyYkCAwEAATANBgkqhkiG9w0BAQsFAAOCAQEAdHV0AMW9MwU70ce1
Auyq6Me0smm39qlF9fWVdFDMLVRj0ftmsc/qfjMPQ8w72dphZoKUWVdpfXlVWFBe
ejdGLNHyQmEshgyX+XI5NjIIapaiPlrhOWg9XI3YXlHDPNHeWO3iDl6ZLRstCHdS
RBwDx1/ulTIpeqpHOdmHZd0JkH7ctejxpELIFIopyNu/19IetPUQ1BxS6DChs/fQ
bIDV4r3ZclTWyczftovyLwxn/H8r6XD/h/eakqzxXk6D3Vd8guaw7V/6Y4TSr6yB
5eYA24ksUMCGJxBtJ6hMqn9QrmUzEwHygwnfgHRzewyS0fp1Fk2Pb/To3PEQzenF
PvOnOA==
-----END CERTIFICATE-----

Hub started at 0.0.0.0:8888
2024-04-28 14:48:18.683 [INF] [listener] Listening on TCP port 8888 at 0.0.0.0
~~~

5. On home Linux, setup pipy&ztm environment like step #2

6. On home Linux, start ztm-agent:
~~~
admin@localhost:~$ pipy ztm-main/agent/main.js
2024-04-28 15:09:13.134 [INF] [listener] Listening on TCP port 7777 at 127.0.0.1
2024-04-28 15:09:13.135 [INF] [worker] Thread 0 started
~~~

7. On home Linux, connect ztm-agent to ztm-hub:
~~~
admin@localhost:~$ curl -s localhost:7777/api/meshes/home-office -d '{"agent":{"name":"home"}, "bootstraps":["52.53.170.7:8888"]}'
{"connected":false,"errors":[{"time":"2024-04-28T15:16:07.965Z","message":"Missing CA certificate"},{"time":"2024-04-28T15:16:07.965Z","message":"Missing agent certificate"},{"time":"2024-04-28T15:16:07.965Z","message":"Missing agent private key"}],"name":"home-office","ca":"","agent":{"name":"home","id":"498135ce-8342-4dca-a03e-92e3aa23d03a"},"bootstraps":["localhost:8888"]}
~~~

So far, we just created a 'mesh' on agent, but does not connect to the mesh(ztm-hub), as we are still missing ca&cert.

8. On home Linux, set CA:

Get CA from step #3, means run this on EC2:
~~~
admin@ip-172-31-15-74:~$ curl -s localhost:9999/api/certificates/ca > ca.txt
~~~

Then on home Linux, post this ca.txt to ztm-agent(you can simply copy ca.txt to home Linx):
~~~
admin@localhost:~$ curl -s localhost:7777/api/meshes/home-office/ca --data-binary @ca.txt
-----BEGIN CERTIFICATE-----MIICoTCCAYkCFCdOGkhKqO7ZpAR3/8dgyIAZ89mLMA0GCSqGSIb3DQEBCwUAMA0xCzAJBgNVBAMMAmNhMB4XDTI0MDQyODE0MzgwMloXDTI1MDQyODE0MzgwMlowDTELMAkGA1UEAwwCY2EwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQCeqgZt4tlY0hqwEWUO2UWoq/u5uO73TCRCjE/KDtHcOK0WKys9R+SpiQvu+k6WDS5bI1RiaT3rIui1W3OceFWDSFhz/gmuCtoBhk32iOqXIF2eVdeTwG8uMmvLi5iOwyYOKQ9j8Idla+aT5W9FOznjy/Br/2RJTrrCZBjSAGkPn5wi+XxBrJTOnctyGKE/clQcdlsN8uRKur2LepAfxgIPts6msRQsktSyTMMgGVYYSgWT9iwc2qRSXZpmKyZdy6izFgIP6dHtKo7ewLNPTN2ForSWSmoPuHhcYltZIz56zcDnO9r4R8pNvdIE2230nGvbWRbXDrQvQSnG+SHcC47FAgMBAAEwDQYJKoZIhvcNAQELBQADggEBAFCEecdesV8CGiJo3tMNsnyq/XY6UnqV4fxF7/C1/4nzDup9amrM09DMJ1ZizL2dXEO2nQKuNx7QNJoTJ1gPM0MvmDrso3k7xdjf6s5cYWbEezJEB2PHkcY/Z/ujCn7ZtUhoWyMM1qbVFMvSwb0OfX7uE40U//2L2t0laYmZXjZoEFQEAc28+wy460HkMXS2y/Lwjoa/ik0GMZ+KIT5K9CRjO9Jrfb0jLEdXUqC2kTt6VRC5onT7uGm+yzfJDD5Q0zTzQGX92Fhge0hT0eAzQNxV48xuB1jbYzgaATwKl8hmmON5rDv3v3qx3sQeW4rgj9qCed1vwk4amYzWVo9wBzs=-----END CERTIFICATE-----
~~~

Then verify CA is created :
~~~
admin@ip-172-31-15-74:~$ curl -s localhost:7777/api/meshes/home-office | jq
{
  "connected": false,
  "errors": [
    {
      "time": "2024-04-28T15:32:14.970Z",
      "message": "Invalid CA certificate"
    },
    {
      "time": "2024-04-28T15:32:14.970Z",
      "message": "Missing agent certificate"
    },
    {
      "time": "2024-04-28T15:32:14.970Z",
      "message": "Missing agent private key"
    }
  ],
  "name": "home-office",
  "ca": "-----BEGIN CERTIFICATE-----MIICoTCCAYkCFCdOGkhKqO7ZpAR3/8dgyIAZ89mLMA0GCSqGSIb3DQEBCwUAMA0xCzAJBgNVBAMMAmNhMB4XDTI0MDQyODE0MzgwMloXDTI1MDQyODE0MzgwMlowDTELMAkGA1UEAwwCY2EwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQCeqgZt4tlY0hqwEWUO2UWoq/u5uO73TCRCjE/KDtHcOK0WKys9R+SpiQvu+k6WDS5bI1RiaT3rIui1W3OceFWDSFhz/gmuCtoBhk32iOqXIF2eVdeTwG8uMmvLi5iOwyYOKQ9j8Idla+aT5W9FOznjy/Br/2RJTrrCZBjSAGkPn5wi+XxBrJTOnctyGKE/clQcdlsN8uRKur2LepAfxgIPts6msRQsktSyTMMgGVYYSgWT9iwc2qRSXZpmKyZdy6izFgIP6dHtKo7ewLNPTN2ForSWSmoPuHhcYltZIz56zcDnO9r4R8pNvdIE2230nGvbWRbXDrQvQSnG+SHcC47FAgMBAAEwDQYJKoZIhvcNAQELBQADggEBAFCEecdesV8CGiJo3tMNsnyq/XY6UnqV4fxF7/C1/4nzDup9amrM09DMJ1ZizL2dXEO2nQKuNx7QNJoTJ1gPM0MvmDrso3k7xdjf6s5cYWbEezJEB2PHkcY/Z/ujCn7ZtUhoWyMM1qbVFMvSwb0OfX7uE40U//2L2t0laYmZXjZoEFQEAc28+wy460HkMXS2y/Lwjoa/ik0GMZ+KIT5K9CRjO9Jrfb0jLEdXUqC2kTt6VRC5onT7uGm+yzfJDD5Q0zTzQGX92Fhge0hT0eAzQNxV48xuB1jbYzgaATwKl8hmmON5rDv3v3qx3sQeW4rgj9qCed1vwk4amYzWVo9wBzs=-----END CERTIFICATE-----",
  "agent": {
    "name": "home",
    "id": "498135ce-8342-4dca-a03e-92e3aa23d03a"
  },
  "bootstraps": [
    "52.53.170.7:8888"
  ]
}
~~~

We can see 'ca' has content now.

9. On home Linux, set cert:

We need to create private key on ca server, run this on EC2:
~~~~
admin@ip-172-31-15-74:~$ curl -s localhost:9999/api/certificates/root -d ''
-----BEGIN PRIVATE KEY-----
MIIEvAIBADANBgkqhkiG9w0BAQEFAASCBKYwggSiAgEAAoIBAQDADsS2RegbUHNt
JYAibEHLDozq5XnyjzbwEDovNF4tNDe9xoVrzV2p7RwrAn7C6cOQvESN0f6856Iu
KXF0sbybmy0xrZXfg2ZPU3neS6O33x0XNgKfhfSZAYkHq/OjDkFo9H7sF1NgEC3S
inSQQT/CefZkLc7xfkOmoM0hbg1TMWGRWfUCJgIiqIUdKRTFGMt1PNBsz5srk+sG
+ykCeQNHuUkSaYyivbBB2q1am3Dx5157jUOgQ484slA5ocEs/hLRYBd0Z+7YkPnb
nLVVm/k4LAWSt/XgE9NnY0S+WDXByW1enkbVZzTElhwtxFNjkAaZ+d/FbUHASlFV
QwWyPLQdAgMBAAECggEABf7wCTi5fFDQqbGoBGsYyrwTjinH2ti5wFjhWCPsZMDi
lJwkAi+RIwLyBC25w2AE6PnXsg3CRCd/Gq3Uiu4Zk0oO6SQgL7Ase4GBpnz6CX1/
rP/UqSJHdpdjrceifY6uYBZx9/Dqe29F3vLPnMlMskeYd5wuf7+PYR5YCRkkdVph
W9TJFDfM8GML+pK8aCi/LBs88q/T83EzsVA8ll9K1qXLUFHeWOBktTpb7DoYMOxc
g5xUsEFr9mdh0pDtg/s6emWhNxYQdxa+huH0q/Idm/IdnkKVwNhMLwYJuDjUSPTL
Oodbh5UR5eOaKk5/2PcHCrT2Vo7ZPtSqCB3q7TEHyQKBgQD6/sB5WL5EJ5+RvuEp
MO3Cfz2xMxFVfRT4AmvzU4QKzkwS47PJLS47jB/mAULu62gUYKptYMAo1/fiVd2O
kYsgxASzWvMvQEtnx5lE1hYRj/9Nlf4jopKk02U0wSAfaPsPWAlwNFk1FVjKT7Vh
ejIbNnkB+Vy5UzWMRT+x9T+xlwKBgQDD4ykCavv+BQvoZ7NnFmatQ8VvEBsIdowR
+89I4EUlxqxHL1AUsgbf3KJca9yVqtax9b6DmBYEDbqms6Am+3MjZa4FKtAkzKv3
+W1ZPNwLbydEk9kZoZiTgvK1Xj7HzAimrmwKj/aKcz5QYJpP0fwStdVReFWf/Tuz
Mo2U6cmWawKBgG/3/X0krZxR4Mlv0ZpCjY5anPbTxUPRzOzmh6nA9AKuDRnQIn/4
e8tssz40CdvzgDa2+NBafN67mYWKsI/NNbekOkSYqivGDt15GVKv/qBPEKFX7EuR
VsHY3Ckwjlf0ySsLJwq7D6CyqS13aX7WuEuTfV/4EflKuXSd39BPi955AoGAPI5p
CxpPtIOS3tHQIDpIm5+r1V3BPaiIPLb/qaPLPJZig88Yjo1KmsH2X2Po2Uvq+zDh
KIVHqREldotpIyPwwCya03YcyoOLVimBqGisDcza8tRR9R6DsHZ22aK8/b8RnZWm
SM2ghcSCqw5yJeLgblhQDdOJhOAgKJGkOzja3OkCgYB0KwTyK7FDoBG5koxPa7ge
LnhkeKzR2wIijsgVD+7uiTP4z+eRGw104BtUl0aanuhCW4ZpgOMLFhjQHimzntWh
p23EQCkn288Rf29QH0N94UT/LgEcSt/oc+ctwTZPsmLWn++m33nRtsEzNlXgq0c0
ZX8IRa+PcLvlW/F9Y5ztyQ==
-----END PRIVATE KEY-----
~~~~

You SHOULD NOT post you private key like me on any public place~ 

Run this on EC2 to get cert:
~~~
admin@ip-172-31-15-74:~$ curl -s localhost:9999/api/certificates/root
-----BEGIN CERTIFICATE-----
MIICozCCAYsCFHEHnPMKtDjxOlKPCmWH0GpgokfEMA0GCSqGSIb3DQEBCwUAMA0x
CzAJBgNVBAMMAmNhMB4XDTI0MDQyODE1NDIxMVoXDTI1MDQyODE1NDIxMVowDzEN
MAsGA1UEAwwEcm9vdDCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMAO
xLZF6BtQc20lgCJsQcsOjOrlefKPNvAQOi80Xi00N73GhWvNXantHCsCfsLpw5C8
RI3R/rznoi4pcXSxvJubLTGtld+DZk9Ted5Lo7ffHRc2Ap+F9JkBiQer86MOQWj0
fuwXU2AQLdKKdJBBP8J59mQtzvF+Q6agzSFuDVMxYZFZ9QImAiKohR0pFMUYy3U8
0GzPmyuT6wb7KQJ5A0e5SRJpjKK9sEHarVqbcPHnXnuNQ6BDjziyUDmhwSz+EtFg
F3Rn7tiQ+ductVWb+TgsBZK39eAT02djRL5YNcHJbV6eRtVnNMSWHC3EU2OQBpn5
38VtQcBKUVVDBbI8tB0CAwEAATANBgkqhkiG9w0BAQsFAAOCAQEANxdDeyMk9btn
1zANvj+SwSUJw3t30HEZi24IbsgzGpODapxBi4F9toQIdPLKpN7wdioeyp4Ep+XQ
NpJ43kQSGrNc2v3Y9GhEbXHzbz7oXpmFstZog4ajaGbjIfeO1Ly6x/5QraAOMJms
gzxywYsbQgDhZ0JkwCmIoRR4y0DgJdOBxjEUcTZJV0LGgQpz/lNjhVLa2AuQohW1
3NKPMCzphY71BAG+q6aqQQL1672UlinnKH3GswUdtjdo0tfOLe24Xe9cgCO7Izs6
Y4AMRvF7gN37dhaqO8NaZBOGu7q9HIvrQpX6YX7p9ZPNzWkkm/Bihi1jPePgHSpS
sbLJ2TRDbA==
-----END CERTIFICATE-----
~~~

Then POST private key to ztm-agent (I store the private key into a file named private-key.txt):
~~~
admin@ip-172-31-15-74:~$ curl -s localhost:7777/api/meshes/home-office/agent/key --data-binary @private-key.txt
-----BEGIN PRIVATE KEY-----MIIEvAIBADANBgkqhkiG9w0BAQEFAASCBKYwggSiAgEAAoIBAQDADsS2RegbUHNtJYAibEHLDozq5XnyjzbwEDovNF4tNDe9xoVrzV2p7RwrAn7C6cOQvESN0f6856IuKXF0sbybmy0xrZXfg2ZPU3neS6O33x0XNgKfhfSZAYkHq/OjDkFo9H7sF1NgEC3SinSQQT/CefZkLc7xfkOmoM0hbg1TMWGRWfUCJgIiqIUdKRTFGMt1PNBsz5srk+sG+ykCeQNHuUkSaYyivbBB2q1am3Dx5157jUOgQ484slA5ocEs/hLRYBd0Z+7YkPnbnLVVm/k4LAWSt/XgE9NnY0S+WDXByW1enkbVZzTElhwtxFNjkAaZ+d/FbUHASlFVQwWyPLQdAgMBAAECggEABf7wCTi5fFDQqbGoBGsYyrwTjinH2ti5wFjhWCPsZMDilJwkAi+RIwLyBC25w2AE6PnXsg3CRCd/Gq3Uiu4Zk0oO6SQgL7Ase4GBpnz6CX1/rP/UqSJHdpdjrceifY6uYBZx9/Dqe29F3vLPnMlMskeYd5wuf7+PYR5YCRkkdVphW9TJFDfM8GML+pK8aCi/LBs88q/T83EzsVA8ll9K1qXLUFHeWOBktTpb7DoYMOxcg5xUsEFr9mdh0pDtg/s6emWhNxYQdxa+huH0q/Idm/IdnkKVwNhMLwYJuDjUSPTLOodbh5UR5eOaKk5/2PcHCrT2Vo7ZPtSqCB3q7TEHyQKBgQD6/sB5WL5EJ5+RvuEpMO3Cfz2xMxFVfRT4AmvzU4QKzkwS47PJLS47jB/mAULu62gUYKptYMAo1/fiVd2OkYsgxASzWvMvQEtnx5lE1hYRj/9Nlf4jopKk02U0wSAfaPsPWAlwNFk1FVjKT7VhejIbNnkB+Vy5UzWMRT+x9T+xlwKBgQDD4ykCavv+BQvoZ7NnFmatQ8VvEBsIdowR+89I4EUlxqxHL1AUsgbf3KJca9yVqtax9b6DmBYEDbqms6Am+3MjZa4FKtAkzKv3+W1ZPNwLbydEk9kZoZiTgvK1Xj7HzAimrmwKj/aKcz5QYJpP0fwStdVReFWf/TuzMo2U6cmWawKBgG/3/X0krZxR4Mlv0ZpCjY5anPbTxUPRzOzmh6nA9AKuDRnQIn/4e8tssz40CdvzgDa2+NBafN67mYWKsI/NNbekOkSYqivGDt15GVKv/qBPEKFX7EuRVsHY3Ckwjlf0ySsLJwq7D6CyqS13aX7WuEuTfV/4EflKuXSd39BPi955AoGAPI5pCxpPtIOS3tHQIDpIm5+r1V3BPaiIPLb/qaPLPJZig88Yjo1KmsH2X2Po2Uvq+zDhKIVHqREldotpIyPwwCya03YcyoOLVimBqGisDcza8tRR9R6DsHZ22aK8/b8RnZWmSM2ghcSCqw5yJeLgblhQDdOJhOAgKJGkOzja3OkCgYB0KwTyK7FDoBG5koxPa7geLnhkeKzR2wIijsgVD+7uiTP4z+eRGw104BtUl0aanuhCW4ZpgOMLFhjQHimzntWhp23EQCkn288Rf29QH0N94UT/LgEcSt/oc+ctwTZPsmLWn++m33nRtsEzNlXgq0c0ZX8IRa+PcLvlW/F9Y5ztyQ==-----END PRIVATE KEY-----
~~~

Then POST cert and verify result:
~~~
admin@ip-172-31-15-74:~$ curl -s localhost:7777/api/meshes/home-office/agent/certificate --data-binary @cert.txt
-----BEGIN CERTIFICATE-----MIICozCCAYsCFHEHnPMKtDjxOlKPCmWH0GpgokfEMA0GCSqGSIb3DQEBCwUAMA0xCzAJBgNVBAMMAmNhMB4XDTI0MDQyODE1NDIxMVoXDTI1MDQyODE1NDIxMVowDzENMAsGA1UEAwwEcm9vdDCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMAOxLZF6BtQc20lgCJsQcsOjOrlefKPNvAQOi80Xi00N73GhWvNXantHCsCfsLpw5C8RI3R/rznoi4pcXSxvJubLTGtld+DZk9Ted5Lo7ffHRc2Ap+F9JkBiQer86MOQWj0fuwXU2AQLdKKdJBBP8J59mQtzvF+Q6agzSFuDVMxYZFZ9QImAiKohR0pFMUYy3U80GzPmyuT6wb7KQJ5A0e5SRJpjKK9sEHarVqbcPHnXnuNQ6BDjziyUDmhwSz+EtFgF3Rn7tiQ+ductVWb+TgsBZK39eAT02djRL5YNcHJbV6eRtVnNMSWHC3EU2OQBpn538VtQcBKUVVDBbI8tB0CAwEAATANBgkqhkiG9w0BAQsFAAOCAQEANxdDeyMk9btn1zANvj+SwSUJw3t30HEZi24IbsgzGpODapxBi4F9toQIdPLKpN7wdioeyp4Ep+XQNpJ43kQSGrNc2v3Y9GhEbXHzbz7oXpmFstZog4ajaGbjIfeO1Ly6x/5QraAOMJmsgzxywYsbQgDhZ0JkwCmIoRR4y0DgJdOBxjEUcTZJV0LGgQpz/lNjhVLa2AuQohW13NKPMCzphY71BAG+q6aqQQL1672UlinnKH3GswUdtjdo0tfOLe24Xe9cgCO7Izs6Y4AMRvF7gN37dhaqO8NaZBOGu7q9HIvrQpX6YX7p9ZPNzWkkm/Bihi1jPePgHSpSsbLJ2TRDbA==-----END CERTIFICATE-----admin@ip-172-31-15-74:~$
admin@ip-172-31-15-74:~$ curl -s localhost:7777/api/meshes/home-office | jq
{
  "connected": true,
  "errors": [],
  "name": "home-office",
  "ca": "-----BEGIN CERTIFICATE-----\nMIICoTCCAYkCFCdOGkhKqO7ZpAR3/8dgyIAZ89mLMA0GCSqGSIb3DQEBCwUAMA0x\nCzAJBgNVBAMMAmNhMB4XDTI0MDQyODE0MzgwMloXDTI1MDQyODE0MzgwMlowDTEL\nMAkGA1UEAwwCY2EwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQCeqgZt\n4tlY0hqwEWUO2UWoq/u5uO73TCRCjE/KDtHcOK0WKys9R+SpiQvu+k6WDS5bI1Ri\naT3rIui1W3OceFWDSFhz/gmuCtoBhk32iOqXIF2eVdeTwG8uMmvLi5iOwyYOKQ9j\n8Idla+aT5W9FOznjy/Br/2RJTrrCZBjSAGkPn5wi+XxBrJTOnctyGKE/clQcdlsN\n8uRKur2LepAfxgIPts6msRQsktSyTMMgGVYYSgWT9iwc2qRSXZpmKyZdy6izFgIP\n6dHtKo7ewLNPTN2ForSWSmoPuHhcYltZIz56zcDnO9r4R8pNvdIE2230nGvbWRbX\nDrQvQSnG+SHcC47FAgMBAAEwDQYJKoZIhvcNAQELBQADggEBAFCEecdesV8CGiJo\n3tMNsnyq/XY6UnqV4fxF7/C1/4nzDup9amrM09DMJ1ZizL2dXEO2nQKuNx7QNJoT\nJ1gPM0MvmDrso3k7xdjf6s5cYWbEezJEB2PHkcY/Z/ujCn7ZtUhoWyMM1qbVFMvS\nwb0OfX7uE40U//2L2t0laYmZXjZoEFQEAc28+wy460HkMXS2y/Lwjoa/ik0GMZ+K\nIT5K9CRjO9Jrfb0jLEdXUqC2kTt6VRC5onT7uGm+yzfJDD5Q0zTzQGX92Fhge0hT\n0eAzQNxV48xuB1jbYzgaATwKl8hmmON5rDv3v3qx3sQeW4rgj9qCed1vwk4amYzW\nVo9wBzs=\n-----END CERTIFICATE-----\n",
  "agent": {
    "name": "home",
    "id": "498135ce-8342-4dca-a03e-92e3aa23d03a",
    "certificate": "-----BEGIN CERTIFICATE-----\nMIICozCCAYsCFHEHnPMKtDjxOlKPCmWH0GpgokfEMA0GCSqGSIb3DQEBCwUAMA0x\nCzAJBgNVBAMMAmNhMB4XDTI0MDQyODE1NDIxMVoXDTI1MDQyODE1NDIxMVowDzEN\nMAsGA1UEAwwEcm9vdDCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMAO\nxLZF6BtQc20lgCJsQcsOjOrlefKPNvAQOi80Xi00N73GhWvNXantHCsCfsLpw5C8\nRI3R/rznoi4pcXSxvJubLTGtld+DZk9Ted5Lo7ffHRc2Ap+F9JkBiQer86MOQWj0\nfuwXU2AQLdKKdJBBP8J59mQtzvF+Q6agzSFuDVMxYZFZ9QImAiKohR0pFMUYy3U8\n0GzPmyuT6wb7KQJ5A0e5SRJpjKK9sEHarVqbcPHnXnuNQ6BDjziyUDmhwSz+EtFg\nF3Rn7tiQ+ductVWb+TgsBZK39eAT02djRL5YNcHJbV6eRtVnNMSWHC3EU2OQBpn5\n38VtQcBKUVVDBbI8tB0CAwEAATANBgkqhkiG9w0BAQsFAAOCAQEANxdDeyMk9btn\n1zANvj+SwSUJw3t30HEZi24IbsgzGpODapxBi4F9toQIdPLKpN7wdioeyp4Ep+XQ\nNpJ43kQSGrNc2v3Y9GhEbXHzbz7oXpmFstZog4ajaGbjIfeO1Ly6x/5QraAOMJms\ngzxywYsbQgDhZ0JkwCmIoRR4y0DgJdOBxjEUcTZJV0LGgQpz/lNjhVLa2AuQohW1\n3NKPMCzphY71BAG+q6aqQQL1672UlinnKH3GswUdtjdo0tfOLe24Xe9cgCO7Izs6\nY4AMRvF7gN37dhaqO8NaZBOGu7q9HIvrQpX6YX7p9ZPNzWkkm/Bihi1jPePgHSpS\nsbLJ2TRDbA==\n-----END CERTIFICATE-----\n"
  },
  "bootstraps": [
    "52.53.170.7:8888"
  ]
}
~~~

10. Reference to #5~#9 steps, setup ztm-agent on office laptop, like this :
~~~
caishu@caishu-macair4 ~ % curl -s localhost:7777/api/meshes/office-home -d '{"agent":{"name":"office"},"bootstraps":["52.53.170.7:8888"]}'

caishu@caishu-macair4 ~ % curl -s localhost:7777/api/meshes/office-home/ca --data-binary @ca.txt

caishu@caishu-macair4 ~ % curl -s localhost:7777/api/meshes/office-home/agent/key --data-binary @private-key.txt

caishu@caishu-macair4 ~ % curl -s localhost:7777/api/meshes/office-home/agent/certificate --data-binary @cert.txt
~~~

And verify result : 
~~~
caishu@caishu-macair4 ~ % curl -s localhost:7777/api/meshes/office-home | jq
{
  "connected": true,
  "errors": [],
  "name": "office-home",
  "ca": "-----BEGIN CERTIFICATE-----\nMIICoTCCAYkCFCdOGkhKqO7ZpAR3/8dgyIAZ89mLMA0GCSqGSIb3DQEBCwUAMA0x\nCzAJBgNVBAMMAmNhMB4XDTI0MDQyODE0MzgwMloXDTI1MDQyODE0MzgwMlowDTEL\nMAkGA1UEAwwCY2EwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQCeqgZt\n4tlY0hqwEWUO2UWoq/u5uO73TCRCjE/KDtHcOK0WKys9R+SpiQvu+k6WDS5bI1Ri\naT3rIui1W3OceFWDSFhz/gmuCtoBhk32iOqXIF2eVdeTwG8uMmvLi5iOwyYOKQ9j\n8Idla+aT5W9FOznjy/Br/2RJTrrCZBjSAGkPn5wi+XxBrJTOnctyGKE/clQcdlsN\n8uRKur2LepAfxgIPts6msRQsktSyTMMgGVYYSgWT9iwc2qRSXZpmKyZdy6izFgIP\n6dHtKo7ewLNPTN2ForSWSmoPuHhcYltZIz56zcDnO9r4R8pNvdIE2230nGvbWRbX\nDrQvQSnG+SHcC47FAgMBAAEwDQYJKoZIhvcNAQELBQADggEBAFCEecdesV8CGiJo\n3tMNsnyq/XY6UnqV4fxF7/C1/4nzDup9amrM09DMJ1ZizL2dXEO2nQKuNx7QNJoT\nJ1gPM0MvmDrso3k7xdjf6s5cYWbEezJEB2PHkcY/Z/ujCn7ZtUhoWyMM1qbVFMvS\nwb0OfX7uE40U//2L2t0laYmZXjZoEFQEAc28+wy460HkMXS2y/Lwjoa/ik0GMZ+K\nIT5K9CRjO9Jrfb0jLEdXUqC2kTt6VRC5onT7uGm+yzfJDD5Q0zTzQGX92Fhge0hT\n0eAzQNxV48xuB1jbYzgaATwKl8hmmON5rDv3v3qx3sQeW4rgj9qCed1vwk4amYzW\nVo9wBzs=\n-----END CERTIFICATE-----\n",
  "agent": {
    "name": "office",
    "id": "7900b5a5-a744-4019-b7d7-2966e3d7a68d",
    "certificate": "-----BEGIN CERTIFICATE-----\nMIICozCCAYsCFA+1FLFq8LtUZESJLUPctfBcz5p+MA0GCSqGSIb3DQEBCwUAMA0x\nCzAJBgNVBAMMAmNhMB4XDTI0MDQyOTAyMzMyNloXDTI1MDQyOTAyMzMyNlowDzEN\nMAsGA1UEAwwEaG9tZTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMx2\n71Jw/PUIEWwiWoVKTrX+z8BxVyJadmRSx55NJXUy8lVVrjITcWNV9LQXFFX52rg4\nw9oi7NxjNd7/JE4bjX1adHl7eHrV+xvc3HYmTiaPtD5Y/CkvGp6JjMvy/LNL8e89\nfHfk/Yy206SpjXKRf1TkG3cpyeGA4BtJq8KbwSOIUcizsxodODj5EsFUrkQPYtso\nYwvj2JEbIu/CZOCAvsxVmQ8XLwIJt53mU3hhgNS7U6pCHX0mJWe/wKL9hdH9ujRk\n792leIH6eeiBUr4FTww0jzBQtH4PiL2QeBAi0x6mD1QeIHKXYVPuivU7A0+P8OKK\nOmmc7acOBtrYUwmGjEsCAwEAATANBgkqhkiG9w0BAQsFAAOCAQEAAeoIn4ZF97PR\nT9rG8UR0mjEVU/9qIRI/0amqq521kWtT7x0ep7WpjFYlx7c8VkzJSh3O//uET1qg\n8lY9nI4vkg1Vzkwup8UgU5OMIxwiMBS6HXokuQHuxhThNwW/tQU4i4QVu2+SxXW2\nNt4JNvPPOM2Wz3/ec+mg09mgcnzJkhm9tM423FEa9vCZIBY/obR9ASkGRgS1K91h\nx+GhuDBWNU72oeUcZYtLSgeuUjKhx7UggVBiRAW+ARjy1XPifbj7rt8mjmAhA8U0\nFSOrvW+/yxutLNYr2/r+TktWXPDiFo1zB32qDyOUPyH2gkSXpzRDLA2mZnp767Mr\nsubG5+Bm8w==\n-----END CERTIFICATE-----\n"
  },
  "bootstraps": [
    "52.53.170.7:8888"
  ]
}
~~~

We can verify both home Linux and office Mac are connected to ztm-hub:
~~~
caishu@caishu-macair4 ~ % curl -s localhost:7777/api/meshes/office-home/endpoints | jq
[
  {
    "isLocal": false,
    "id": "498135ce-8342-4dca-a03e-92e3aa23d03a",
    "name": "home",
    "ip": "13.60.3.130",
    "port": 48254,
    "heartbeat": 1714359925201,
    "online": true
  },
  {
    "isLocal": true,
    "id": "7900b5a5-a744-4019-b7d7-2966e3d7a68d",
    "name": "office",
    "ip": "60.21.107.170",
    "port": 20349,
    "heartbeat": 1714359931913,
    "online": true
  }
]
~~~

11. Create a 'service' on home Linux:
~~~
curl -s localhost:7777/api/meshes/home-office/endpoints/498135ce-8342-4dca-a03e-92e3aa23d03a/services/tcp/9090 -d '{"host":"localhost","port":9090}'
~~~

And verify result:
~~~
admin@ip-172-31-15-74:~$ curl -s localhost:7777/api/meshes/home-office/endpoints/498135ce-8342-4dca-a03e-92e3aa23d03a/services | jq
[
  {
    "name": "9090",
    "protocol": "tcp",
    "endpoints": [
      {
        "id": "498135ce-8342-4dca-a03e-92e3aa23d03a",
        "name": "home",
        "isLocal": true
      }
    ],
    "isDiscovered": true,
    "isLocal": true,
    "host": "localhost",
    "port": 9090
  }
]
~~~

12. Create 'ports' on office Macos and point it to service 9090 on home Linux:
~~~
curl -s localhost:7777/api/meshes/office-home/endpoints/7900b5a5-a744-4019-b7d7-2966e3d7a68d/ports/0.0.0.0/tcp/18080 -d '{"target":{"service":"9090"}}'
~~~

And verify the result:
~~~
caishu@caishu-macair4 ~ % curl -s localhost:7777/api/meshes/office-home/endpoints/7900b5a5-a744-4019-b7d7-2966e3d7a68d/ports | jq
[
  {
    "mesh": "office-home",
    "protocol": "tcp",
    "listen": {
      "ip": "0.0.0.0",
      "port": 18080
    },
    "target": {
      "endpoint": null,
      "service": "9090"
    }
  }
]
~~~

13. Verify and access home service 8080 on office macos :
~~~
caishu@caishu-macair4 ~ % curl -i http://localhost:8080/
HTTP/1.1 200 OK
content-length: 11
connection: keep-alive

Hi, there!
~~~

Yeah! It works.