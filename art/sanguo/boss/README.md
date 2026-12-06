# Boss 图集（2026-12-06）

六个 Boss：管亥 guanhai、张梁 zhangliang、张角 zhangjiao、孟获 menghuo、祝融夫人 zhurong、兀突骨 wutugu。
每个一张 `<id>.png` + `<id>.json`，帧为 `[x,y,w,h,ax,ay]`（ax 为格中心横坐标，ay 为脚底），朝右，水平镜像使用。
帧名（共 25）：idle0 idle1 walk0-3 windup0 windup1 strike0 strike1 recover jump0 air land castw0 castw1 cast0 cast1 hurt stun0 stun1 fall down getup face
- windup=蓄力前摇，strike=重击，recover=收招喘息，jump0/air/land=起跳/腾空/落地砸地，castw=施法前摇，cast=施法释放（投射物由代码另出，释放帧不画投射物），stun=眩晕（兀突骨为破甲），getup=起身，face=头像。
- 已知：管亥 windup0/windup1 刀尖在左边被出图时切平（待重画或手修）。
- 张角为新版（25 帧），替换 art/sanguo/yellow 里旧的 16 帧张角。
