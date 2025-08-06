
以下是配置 Flomesh ZTM Tunnel 的完整且正确的步骤：

#### 1\. 创建 Outbound（出口）

在需要被访问的服务器上（即目标设备），通过以下命令创建隧道出口。

```bash
ztm tunnel open outbound tcp/greeting --targets 127.0.0.1:8080
```

  * **`ztm tunnel open outbound`**: 这是创建隧道出口的固定前缀。
  * **`tcp/greeting`**: **`tcp`** 是隧道的协议类型，**`greeting`** 是您为这个隧道出口起的自定义名称。
  * **`--targets 127.0.0.1:8080`**: 指定隧道出口所指向的本地服务地址和端口。您可以像您提到的那样，使用多个 `--targets` 参数来指定多个后端服务地址。

#### 2\. 创建 Inbound（入口）

在发起访问的设备上（即您的电脑），通过以下命令创建隧道入口。

```bash
ztm tunnel open inbound tcp/greeting --listen 18080
```

  * **`ztm tunnel open inbound`**: 这是创建隧道入口的固定前缀。
  * **`tcp/greeting`**: 这个名称必须与您在创建 Outbound 时指定的隧道协议和名称**完全一致**。
  * **`--listen 18080`**: 在您的设备上创建一个本地监听端口。所有发往这个端口的流量都会通过隧道发送到目标服务。

这样配置完成后，您在本地访问 `127.0.0.1:18080`，实际上就等同于访问了服务器上的 `127.0.0.1:8080` 服务，所有流量都经过 ZTM 的加密隧道传输。
