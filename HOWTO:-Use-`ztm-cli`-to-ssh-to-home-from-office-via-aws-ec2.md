## ztm cli introduction
The latest commit of ztm supports a new feature - a command line tool called `ztm cli`. This feature is currently planned to be released in Release 0.0.3, and early users can compile it themselves to try this feature.

ztm is an all-in-one packaging mode, all required resources are in the compiled executable file. If compiled, the executable file is [ztm-source]/bin/ztm. The following demonstrates how to connect the home and office networks through an AWS cloud host, and access the home host through SSH in the office.

## Operation process

1. Apply for an aws ec2 cloud host. For simplicity of configuration and description, we give this cloud host a domain name demo.icurl.io . Put the ztm executable file into the /usr/local/bin/ directory

2. Adjust the security policy of the cloud host and open port 8888. (ztm hub does not need to run on port 8888, such as standard port 443, but binding low-end ports requires privileged user operations. For security reasons, ztm hub runs on port 8888 by default)

3. Start the ca process on the cloud host. I'm used to using screen to run
~~~bash
admin@ip-172-31-26-200:~$ ztm run ca
2024-05-20 22:47:01.223 [INF] [listener] Listening on TCP port 9999 at 0.0.0.0
~~~

4. Start the hub process on the cloud host
~~~bash
admin@ip-172-31-26-200:~$ ztm run hub
   hub
   agent
MIICoTCCAYkCFHACpkrW9ZY15NB8TiagkLakGbtcMA0GCSqGSIb3DQEBCwUAMA0x
CzAJBgNVBAMMAmNhMB4XDTI0MDUyMDIyNDcwMVoXDTI1MDUyMDIyNDcwMVowDTEL
MAkGA1UEAwwCY2EwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQCkVbdN
kEQ8sFjvdI2/t03ZcO1lXchQzYBVbaV8e/oe1YcA7z6jyiqaDJIP0MnVapcTZz9q
y3khxvQsEe+UU2Xu78Gq/7afLUpKSBSvnPyD5h240Xtpc2QWxq9DHwHrpnv6ZVvp
nQ8vEswX+ETuGofcO9LJcIdBFUU/EnWYsNyjWSmUkr8W46lscZRKdPhvRbKeEai9
8yy5waG3nvKuy4VwofiMTiUVzl9BL8kOv+79580YodsZkFuMUIdw4Z7zoCRvX6a5
TKcf6IF2qhnUTzTF9rX3OnwSvn4j9MhxW4wh/6a/qbIRenxM9ujDpQRaSh1Mu44b
WoxzPLELkse8BYZDAgMBAAEwDQYJKoZIhvcNAQELBQADggEBAJlCqqaLodROX4PL
tvY3jPxi4Ntu9rVpFQxA+c+v1oroK0sUiyVZ0jVb72xRVfnV+Jf9Q86AMEfPowDQ
AynzqlcSVPBVmQ7DPtGybJURRljKzvyLg9xGxhuM0GfZMIZ5ZQpm1fe/PkT9R60T
P8TRDSVKRGjHACIsnR/TDvOmcUhh6eYiM/8mE4QJDI0YBECPkc4fNNOb/4w7dQ4K
/6RcbbbQbqQoPdYVMvMQARFxHGLoJOvJb7Jl2VI7fk5rA6c0fGnhm/T86a2EdumA
mz85hJXRB8qKuYqyfXBfpstCCF0N4kq2jyX3Z4x8zUHJxDAfrRHvjFn58Cqv/CH7
zobC6C0=
-----END CERTIFICATE-----

===============
Hub certificate
===============
-----BEGIN CERTIFICATE-----
MIICoDCCAYgCFHHPSHJYIMJmlpGJVhP0psOD7LxBMA0GCSqGSIb3DQEBCwUAMA0x
CzAJBgNVBAMMAmNhMB4XDTI0MDUyMDIyNDcxMloXDTI1MDUyMDIyNDcxMlowDDEK
MAgGA1UEAwwBMDCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAJfpsRB2
7QDp1r58w8YEYkA2dbIfi7g/j9LDF3b0YR9a2AVwszVUwu/nqFuVFI0s4dUIUWuO
KlNQdg1nUbHh6+Gmc6MgVmt/aNd/0PDF8eLH9Bi9BLLyJpcicDsUJDrmUnVpDcAW
adpKHHsCoDy/ZhPv9Rnhy/0qEGYSNi/vo+7V8SXJYDeL+gPbhh05jXpDkaTXHo7j
+6CimdS7TjG0VzzhAhzbyfwf1x6dN/t4CxaDkYvUvaGxLHNJc2L6i05BKUzvdlz0
QDJtQKGpWYeiKdvTxLHGWglxndFD5vSY3AGOk5dHYkvsbbN6UOm10IK7+FrAaHRs
YOmshd9LYy0sntkCAwEAATANBgkqhkiG9w0BAQsFAAOCAQEASkcGAS0Qsq3RhIOB
Ph2vSzXuq+2YFMR5wjAmzc/dcNGCWisyqR/zXkyRu3P0o3RvZsG5J0UxQqymgXOR
1fw1ad1XlN0P2eKKlJ8WCnFvH163b8eh4gSyEvhaKjIcKYWAWAnXJ6Y/uagG8I0z
zcIHwCh/oyLEwZqdBYP+1XqJng8xgL7YSOh6gSMrWz7Vxp86ZVgrLBUoOhOHScCC
00xer93C9rdpen1PXGwF8Sho3iDjPy8MfU3xsPAantiD+0CdX5Iwx0bAqEIlK7VAQ
xNffLmeYWB+o1ZffTYy9kvmmJJrTdnxGbpx9VCrmHp++o8PYv7Pu4Lf+Wcqb+INm
wHC1Ng==
-----END CERTIFICATE-----

2024-05-20 22:47:12.222 [INF] [listener] Listening on TCP port 8888 at 0.0.0.0
2024-05-20 22:47:12.224 [INF] Hub started at 0.0.0.0:8888
~~~

5. Add a user named "home-agent" on the cloud host:
~~~bash
admin@ip-172-31-26-200:~$ ztm invite home-agent --bootstrap demo.icurl.io:8888 > home-agent.json
~~~

6. Add a user named "office-agent" on the cloud host:
~~~bash
admin@ip-172-31-26-200:~$ ztm invite office-agent --bootstrap demo.icurl.io:8888 > office-agent.json
~~~

7. Download home-agent.json to your home host, start ztm agent on your home host and import this json. ztm is cross-system, so you can run ztm agent on linux/windows/macOS, the commands are exactly the same. My host is macOS
~~~bash
caishu@caishu-macair4 ztm % ztm run agent &
caishu@caishu-macair4 ztm % ztm join demo-icurl --as home-agent --permit home-agent.json
~~~

8. Refer to step #7, download office-agent.json to the office host, start ztm, and import office-agent.json:
~~~
ztm run agent &
ztm join demo-curl --as office-agent --permit office-agent.json
~~~

9. As a demonstration, we turned port 22 (sshd service) at home into a service, so that I can use ssh to remotely access macos at home in the office (execute the following cli command at home):
~~~
ztm create service 'tcp/home-sshd' --host 127.0.0.1 --port 22
~~~

10. Map the service in the previous step to the local computer on the office host (create a ztm port):
~~~
ztm create port 'localhost/tcp/22222' --mesh demo-icurl --service 'tcp/home-sshd'
~~~

11. Verification. Access the local port 2222 via ssh on the office host and log in to the macos host at home:
~~~
ssh -p 22222 caishu@localhost
~~~

## in conclusion

At this point, we use ztm cli to open up the communication between the home and office hosts, so that we can access the sshd service at home in the office. The whole process includes the following steps:
1. Create a cloud host and install ztm
2. Modify the cloud host security policy and open port 8888
3. Start the ca and hub services on the cloud host
4. Use the `ztm invite` command on the cloud host to create the required configuration files for the home host and office host.
5. Use the `ztm join` command to import the configuration file on the home host and office host to complete "join mesh"
6. Use the `ztm create service` command to create (register) the home-sshd service on the home host
7. Use the `ztm create port` command on the office host to create a port pointing to the home-sshd service