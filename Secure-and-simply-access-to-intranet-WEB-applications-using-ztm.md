KnONRf3W\nNix+c2jfm3JRbayBTRpDVJKawCpmc7zMI/lqRgWTP4lCBaG0UMnPMqQx70ixtLz4\nfDbrTOXB3yko0QmnbRuSNKbgrhtOoCm8yLMQKwqDYq/Ek8UuMQUBdB9bsfo1MpmB\n8lYos4U51skA/qJFDwnUzz88KaZHa5NPedw6OIOORn70XMgIcJGOedUIRoquYIcY\nghROkqZDgtBHOuybkEWlps/K0eoMXY8m86qbLBJt0QKBgQD0S+yOq46NUkSHfZOU\n5MnYkuw/RkZMDAF4z2Ap+Ht8Q4pk2LMqqmkAPdsNxlnBuUf8QzJZKDjXa6Dz6suj\nfdy0uPf7DpyHPWKsNGADgTQULt3ZFwgzweTjsm/iDOEVlb18lJX5BUZFlJ8fZqxf\n2C9SquDb3lvMfIXzW3/Rn6AmLQKBgQDc9j+ac2PqvbGnTR9NeU+MuPmOpo4+82Tu\nx3//mUpLXY7ktpxza2bLiWUQWV0yxc+K+BQRxvq63razbqV5UAFfbdX/KEzltZ+o\nqkDcKJFiEWhJfx70nx8QuyjBhSbMJ+jfUZGLWkxpqhCgWySKRNrM91u3yZ3EDpHy\nBoM3jPIssQKBgQDx7urj0+SF8k4pvGRWlUmMMNzEQQ1HLLCcewrqJcntI1pASxcM\njt0Tvy5b8u5a2un+WnHXN+0q8czhIsrvK6tSUshLGopLqLA6iFf5wI/Z2RwdbSDT\nWRcbpFAHFugmHzgb026+wcl5CRmY2G6nMIqVHOM4+3oABeYGPrxT1fidNQKBgGbO\nO7GE1ow1Th7lBxdoxdZXieURIUWwwNlIAQnPLH38Pau0Ov6Ijf9NIbSFn5Mr7fBe\nlBfhWG7xiFfbtynGS5024UYiXgTSiEJVVHAaf+n852SqvKBcGHwUWFYRuYdrWjHt\nJaaMkNjow2uYfFvIxXRv8kCEkd7SWJ0e4pZKAbNBAoGAO9q/3Uq2QepLZs9huaBD\nos3+4IZXd3PAJMRcAL2WPCYMzwhg7eh6ZqQPgQk9yW9uUggXFwaz+Dqfg5BRKqSm\ns9wb2ymFEvk28IBp1EWaZBCEVQDS/dPOZZi73WzI2DIKthFq7fA0hi4R6JqBXyN5\nwYChh3iAufRFj6dINN/4AP0=\n-----END PRIVATE KEY-----\n"
},
"bootstraps":["127.0.0.1:8888"],
"service": "chatgpt",
"endpoint": "ced79856-c554-409a-bfcd-02ffc6e50aec"
}
~~~

The semantics of each parameter here are as follows:
1. name. This is the name of the app
2. icon. This is the icon displayed on the ztapp app, which is a base64-encoded png image
3. url. This is the address that the user needs to access. If this parameter is not present, the ztapp client will access the address 127.0.0.1:[localport]. The difference here is that when this parameter is declared, the ztapp client will configure the socks proxy to access this url; otherwise, the ztapp client will directly access the url. The localport here is a local port randomly assigned within ztapp, which is mapped to the port of the remote service
4. ca. This parameter is the certificate required to access the ztm hub
5. agent. This parameter registers the user's ztapp client as a ztm agent
6. bootstrap. This parameter is the address of the ztm hub
7. service. This parameter indicates that this service on ztm is mapped to the local
8. endpoint This parameter is the endpoint of the service provider

## Summary
By introducing ztapp, the most important thing is to introduce two capabilities based on ztm:

1. app.json, application configuration file. The introduction of this configuration file simplifies the client configuration process of ztm

2. Client built-in browser. By introducing the built-in browser, users access ztapp through the built-in browser, so it has better security and user experience. When users use the system browser to access applications, the system browser usually has additional behaviors, such as some specific plug-ins accessing specific addresses, which are often the source of information leakage. And different users may use different brands and versions of browsers to access applications on different systems. Compatibility work for these differences is often not easy.

Based on ztm, ztapp provides end users with convenient, secure and unified internet access to intranet WEB applications.