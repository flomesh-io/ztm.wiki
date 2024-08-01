## Problem Description:

I have two separate workspaces: my office and home, each employing distinct computer systems. While at the office, I am granted access to the internal network via my workstation through the domain https://oa.abc-company.internal. I wish to explore methods of accessing the company's internal office network from the comfort of my home, utilizing my laptop.

## Method:

### General

There are similarities between the scenario you described and the one outlined in https://github.com/flomesh-io/ztm/wiki/HOWTO:-How-to-access-my-home-Linux-from-office-macOS-by-ztm. However, the key differences lie in your scenario involving the HTTPS service and utilizing a domain name for access. Most applications that employ domain names, such as the OA system, have Cross-Origin Resource Sharing (CORS) restrictions and typically implement some form of domain-based automatic redirection, such as Single Sign-On (SSO), rendering simple port mapping ineffective.

The typical approach in such cases is as follows: First, deploy a SOCKS proxy on the application side. Subsequently, on the client side, employ a browser that supports "Proxy DNS," such as Firefox. Then, using Ztm, map the SOCKS proxy port to the client side, enabling seamless access to the OA system from your home network.


<img width="1211" alt="topology" src="https://github.com/flomesh-io/ztm/assets/22153456/df8b6246-332f-4b55-a36e-9caeb5d22b99">

Numerous strategies exist to operate a socks service in an office environment. One approach involves utilizing the Squid software. However, a more straightforward method is available. This method leverages the pipy software, which supports the socks protocol. Consequently, executing a specific script on an office computer makes it possible to initiate a fundamental socks proxy.


```JavaScript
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
```

Save this script to a file like socks.js and just run it with pipy (either with Linux/Macos term start or windows cmd start):

```bash
admin@ip-172-31-15-74:~$ pipy socks.js
2024-05-12 11:53:34.736 [INF] [listener] Listening on TCP port 9090 at 0.0.0.0
2024-05-12 11:53:34.736 [INF] [worker] Thread 0 started
```

So, the whole process is roughly as follows:
1. Deploy the ztm hub in the public cloud. https://github.com/flomesh-io/ztm/wiki/HOWTO:-How-to-access-my-home-Linux-from-office-macOS-by-ztm%3F#deploy-the-ztm-hub

2. deploy and start a ztm agent on the office computer, we call it agent-office. you can refer to https://github.com/flomesh-io/ztm/wiki/HOWTO:-How-to-access-my-home-Linux-from-office-macOS-by-ztm%3F#join-the-mesh

3. Start the socks service on the office computer, listening on port 9090.

4. Configure the socks service on the office computer agent-office, the procedure can be found at https://github.com/flomesh-io/ztm/wiki/HOWTO:-How-to-access-my-home-Linux-from-office-macOS-by-ztm%3F#expose-your-first-service . Verify the result:

  ```bash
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
  ```

5. Start a ztm agent on your home computer, which we call agent-home. The process can be found at https://github.com/flomesh-io/ztm/wiki/HOWTO:-How-to-access-my-home-Linux-from-office-macOS-by-ztm%3F#join-the-mesh

6. Configure ztm port 19090 on agent-home to point to the socks service of agent-office. The configuration process can be found at https://github.com/flomesh-io/ztm/wiki/HOWTO:-How-to-access-my-home-Linux-from-office-macOS-by-ztm%3F#create-local-port-for-accessing . The result of the configuration is as follows:

```bash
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
```

7. Configure the socks proxy in your home computer, for example, this is how I configure it in firefox:

<img width="1432" alt="Firefox with socks" src="https://github.com/flomesh-io/ztm/assets/22153456/8b3db823-8541-421b-aeca-9268761219a2">

After finishing the configuration, you can access the OA system in your office by typing https://oa.abc-company.internal in firefox.
