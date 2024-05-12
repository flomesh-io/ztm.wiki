## Problem Description:

I can access my company's internal OA system from my office computer, the OA system uses an internal domain name to access https://oa.abc-company.internal . How can I configure ztm so that I can access OA from home?
## Method:

### General
There are similarities between this scenario and https://github.com/flomesh-io/ztm/wiki/HOWTO:-How-to-access-my-home-Linux-from-office-macOS-by-ztm%3F, but the differences are mainly in the fact that this scenario uses the https service and it uses a domain name for access. Most applications that use domains, such as OA, have CORS restrictions and usually have some kind of domain-based autohopping, such as SSO, which makes it impossible to simply use “port mapping”. The common way is like this: deploy a socks proxy on the application side, then use a browser that supports “Proxy DNS” on the client side, such as firefox; then map the port of this socks proxy to the client side using ztm. The topology looks like this:


<img width=“1211” alt=“topology” src=“https://github.com/flomesh-io/ztm-draft/assets/22153456/c3fac754-c6fe-4a32-b1d3-4de87fbc6130”>

There are many ways to run a socks service in the office, such as running squid, but here's an easier way. ztm is built on top of pipy, which supports the socks protocol, so you can start the simplest socks proxy on your office computer with the following script:
~~~JavaScript
var $target

pipy.listen(9090, $=>$
  .acceptSOCKS(
    function (req) {
      $target = `${req.domain}:${req.port}`
      println($target)
      return true
    }
  ).to($=>$
    .connect(() => $target)
  )
)
~~~

Save this script to a file like socks.js and just run it with pipy (either with Linux/Macos term start or windows cmd start):
~~~bash
admin@ip-172-31-15-74:~$ pipy socks.js
2024-05-12 11:53:34.736 [INF] [listener] Listening on TCP port 9090 at 0.0.0.0
2024-05-12 11:53:34.736 [INF] [worker] Thread 0 started
~~~

So, the whole process is roughly as follows:
1. Deploy the ztm hub in the public cloud. https://github.com/flomesh-io/ztm/wiki/HOWTO:-How-to-access-my-home-Linux-from-office-macOS-by-ztm%3F# deploy-the-ztm-hub

2. deploy and start a ztm agent on the office computer, we call it agent-office. you can refer to https://github.com/flomesh-io/ztm/wiki/HOWTO:-How-to-access-my-home-Linux-from- for the process. office-macOS-by-ztm%3F#join-the-mesh

3. Start the socks service on the office computer, listening on port 9090.

4. Configure the socks service on the office computer agent-office, the procedure can be found at https://github.com/flomesh-io/ztm/wiki/HOWTO:-How-to-access-my-home-Linux-from-office-macOS-by -ztm%3F#expose-your-first-service . Verify the result:
~~~bash
admin@ip-172-31-15-74:~$ curl -s localhost:7777/api/meshes/home-office/endpoints/498135ce-8342-4dca-a03e-92e3aa23d03a/services | jq
[
  {
    “name”: “9090”,
    “protocol”: “tcp”,
    “endpoints”: [
      {
        “id”: “498135ce-8342-4dca-a03e-92e3aa23d03a”, “name”: “agent-office”, “endpoints”: {
        “name”: “agent-office”,
        “isLocal”: true
      }
    ], “isDiscovered”.
    “isDiscovered”: true, “isLocal”: true, “isLocal”: true, “isDiscovered”.
    “isLocal”: true, “host”: “localhost”, “isLocal”: true
    “host”: “localhost”, “port”: 9090
    “port”: 9090
  }
]
~~~

5. Start a ztm agent on your home computer, which we call agent-home. The process can be found at https://github.com/flomesh-io/ztm/wiki/HOWTO:-How-to-access-my-home-Linux-from-office- macOS-by-ztm%3F#join-the-mesh

6. Configure ztm port 19090 on agent-home to point to the socks service of agent-office. The configuration process can be found at https://github.com/flomesh-io/ztm/wiki/HOWTO:-How-to-access-my-home-Linux-from-office-macOS-by-ztm%3F#create-local-port- for-accessing . The result of the configuration is as follows:
~~~bash
caishu@caishu-macair4 ztm % curl -s localhost:7777/api/meshes/office-home/endpoints/7900b5a5-a744-4019-b7d7-2966e3d7a68d/ports | jq
[
  {
    “protocol”: “tcp”,
    “listen”: {
      “ip”: “0.0.0.0”,
      “port”: 18080
    },
    “target”: {
      “endpoint”: null,
      “service”: “9090”
    },
    “open”: true
  }
}, “open”: true }
~~~

7. Configure the socks proxy in your home computer, for example, this is how I configure it in firefox:
<img width=“1432” alt=“firefox socks proxy settings” src="https://github.com/flomesh-io/ztm-draft/assets/22153456/b49eb084-fb97-49c5- b28d-5650f2ce3b61">

After finishing the configuration, you can access the OA system in your office by typing https://oa.abc-company.internal in firefox.
