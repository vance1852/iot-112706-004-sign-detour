# 渠边绕行标志联调

用可变指示牌的读回与实际路网核对绕行窗口。 站点、班次和观测均为合成资料，设备端只在本机回环地址监听。

## 本地运行

使用 Python 3.11 和标准库。运行资料检查、启动设备接口并核对接口行为的命令如下。

```text
python device_peer.py inspect
python device_peer.py serve
python -m unittest -v
```

换一套演练时，给 inspect 或 serve 指定 --case，目录里放 station.json 和 wire.ndjson。端口默认 8076，可通过 --port 指定。

## 站点资料

boards 的 atomic 为 screen 表示只支持整屏更新，face 表示支持单面。断线后的屏幕保持到 hold_s，届时如有 default_faces 可作为可标定默认显示。入口的区域承诺只绑定实际驶入的方向。 入口面以入口编号和 in 标记，其余面以所在路口及来向边标记。只报告了部分面时，整屏更新声明不能代替其余各面的读回。

所有时间是本地演练秒。路网 edge 的 from/to 给出通行方向，面板上的指令是下一条边或现场引导。

## 设备接口

- GET /station 返回当前站点资料。
- POST /advance 接收含 through 的 JSON 对象，公布截至该游标的观测。开始时未公布任何观测。
- GET /events 使用 after 和 limit 按到达顺序读取已经公布的观测，返回 events 与 next。after 为已读的最后游标，默认 0。limit 默认为 100，最大 500。at 表示到达时刻，fields 内单独给设备观察时刻，可以比先前收到的观测早。
- POST /commands 接收包含 target、operation、ref 的 JSON，可带 params。202 表示设备侧收件，返回收件序号和 ref。
- GET /commands 返回本次模拟会话收到的请求，可在设备台交叉核对。事先采集的观测须由 /advance 公布。

set_faces 面向面板，params 带 ver 与按面索引的 faces。read_display 请求获取实际面的读回。

## 观测字段

- `plan`  ref、faces、starts_s，是一批目标指引。faces 键为面标识，值为下一边或 staff。
- `display`  board、ver、faces、at_s，是逐面或整屏现场读回。
- `receipt`  board、ref、stage，只是设备报告的接单阶段 received。
- `link`  board、up、at_s，是连通观测。
- `road`  edge、open、at_s，为路网管理者确认的路段状态。
- `entered`  entry、direction、group、at_s，登记一批已顺入口导入的车辆。
- `departed`  group、exit、at_s，是已通过出口的现场凭据。
