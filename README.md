# 《小城市经营》

浏览器里就能玩的 3D 城市经营模拟游戏：在 12×12 的地块上盖 28 种建筑、走 5 条发展路线、拉公交线路，看昼夜四季与天气变化，把一座小城经营成大都市。

**在线试玩：https://teatump-ops.github.io/xiao-cheng-shi-jing-ying/**

打开就能玩，不用下载安装；手机、电脑都能玩。

## 玩法亮点

- **28 种建筑**：住宅、商业街、工厂、学校、医院、警察局、消防站、公园、电厂、银行……23 种基础建筑，外加 5 种路线专属建筑，全部可以升级到 5 级。
- **5 条发展路线**：工业、生态、科技、商业、旅游。每条路线有专属建筑、政策与科技树（共 45 项科技、15 条政策），选定路线后按月获得科技点。
- **公交系统**：人口达到 60 且建筑达到 10 栋后可以画公交线路，站点周围 2 个地块内的住宅算被覆盖，覆盖率影响商业客流与工业货运。
- **动态环境**：昼夜循环、四季变化、六种天气（晴、多云、小雨、暴雨、大雾、降雪）、动态街景（行人、车辆按时段与街区流动）、自由观景（时间、季节、天气、镜头都可以手动调）。
- **经营系统**：人口、满意度、治安、教育、污染、绿化、财政七项指标互相影响；建筑会出问题，要花钱处理；大事件、灾害、定期事件随时发生，选完才知道真实后果。
- **成就与目标**：22 个成就、9 个阶段目标、10 个彩蛋，还有 7 章 22 步的新手教程。
- **中英双语**：首次进入可选中文或 English，随时可以切换。

## 操作

- **手机**：单指拖动平移地图，双指扭转旋转视角，捏合缩放；地图下方有个圆盘，按住左右转视角、上下调俯仰，中间 ◎ 回到默认角度。
- **电脑**：左键拖动平移，右键拖动旋转，滚轮缩放；键盘方向键也可以转视角；点地块建设或查看。
- **点地块**：点任意地块打开建筑选择或建筑详情。

## 存档

- 进度自动保存在本设备浏览器的本地存储里，下次打开接着玩。
- 换设备：游戏里导出存档码，在新设备上导入就能接着玩（存档码也可以当备份用）。

## 技术

- 这个仓库里是静态版：单个 HTML 文件，内联 Three.js 0.149.0，打开即玩，无需构建、无需服务器。
- 另有测试版（不在这个仓库里）：React 19 + TypeScript + Three.js 0.187 + Tailwind CSS，带服务端存档。
- 当前版本：静态版 v54。

## English

*Xiao Cheng Shi Jing Ying* is a 3D city-building simulation game that runs in the browser: build 28 building types on a 12×12 map, choose from 5 development routes, draw bus lines, and watch day/night, seasons and weather change as your town grows into a metropolis. Play online at https://teatump-ops.github.io/xiao-cheng-shi-jing-ying/ — no download needed, bilingual (Chinese/English).
