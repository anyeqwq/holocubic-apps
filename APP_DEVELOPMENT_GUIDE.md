# Holocubic 桌搭 App 开发指南

本文结合两个项目说明如何开发应用：

- 当前仓库 [`holocubic-apps`](https://github.com/clocteck/holocubic-apps) 提供可放到 SD 卡运行的 Lua App、Service、资源和示例；
- [`holocubic-nes-esp32`](https://github.com/clocteck/holocubic-nes-esp32) 展示如何把性能敏感的 C/C++ 代码编译成 ESP32-S3 动态模块，再由 Lua App 加载。

本文研究 `holocubic-nes-esp32` 时对应提交为
[`568f7ba`](https://github.com/clocteck/holocubic-nes-esp32/commit/568f7ba8b5c5fded5882ea373a596f47a2f756da)。
后续仓库或设备固件升级后，接口可能变化，请以设备所用固件的 ABI 头文件为准。

## 1. 先确定开发层级

这两个仓库不是同一层代码，也不能把 NES 仓库当成完整设备固件：

| 层级 | 适合做什么 | 技术 | 是否需要编译 |
| --- | --- | --- | --- |
| Lua App | 时钟、天气、相册、信息看板、菜单、轻量游戏 | Lua + LVGL | 否 |
| Lua Service | 后台采集、WebUI、设备间通信 | Lua + HTTP/MQTT/WebSocket | 否 |
| 动态模块 | 模拟器、编解码、DSP、高帧率绘制 | C/C++ + Host ABI | 是，目标为 ESP32-S3 `.so` |
| 设备固件 | 传感器驱动、动作到按键的映射、Lua/LVGL 宿主 | 不在这两个仓库完整提供 | 通常是 |

**推荐顺序：先用 Lua 做完整功能，确认 CPU 或刷新率确实成为瓶颈后，再把热路径下沉到动态模块。**
普通桌面 App 不应从 NES 模块工程起步。

## 2. 设备动作和 App 收到的事件

用户看到的是“左摆、右摆、后摆、HOME”，Lua App 看到的则有两套输入。

### 2.1 固件解释后的按键事件

普通菜单优先监听 `key`：

```lua
key.on(key.LEFT, function(evt_type, ts_ms)
  if evt_type == key.START then
    -- 向左选择
  end
end)

key.on(key.RIGHT, function(evt_type, ts_ms)
  if evt_type == key.START then
    -- 向右选择
  end
end)

key.on(key.UP, function(evt_type, ts_ms)
  if evt_type == key.LONG_REPEAT then
    -- 长动作确认；需要在 App 内防止重复执行
  end
end)

key.on(key.HOME, function(evt_type)
  if evt_type == key.SHORT then
    app.exit()
  end
end)
```

当前 Launcher 的实际映射是：`LEFT`/`RIGHT` 在 `START` 时移动选项；`UP` 进入长按后，收到至少一次
`LONG_REPEAT` 才启动选中 App；`DOWN` 短事件刷新列表、长事件重新扫描 App。`README_LUA.md`
记录的底层按键长按阈值约为 800 ms，重复周期约为 200 ms。

因此，“后摆两秒确认”更准确的表述应是：**现有固件把某个持续倾斜动作转换成 `key.UP` 长事件，Launcher
再据此确认。** 两个 App 仓库都没有完整展示动作识别驱动，不能仅凭这些源码断言所有固件版本的方向和阈值
都严格等于“后摆两秒”。如果真机行为不同，应先打印 `key.on(function(code, type, ts) ... end)` 的事件验证。

### 2.2 连续 IMU 姿态

需要液体、飞机、水平仪等连续效果时，可直接订阅姿态：

```lua
local pose = { roll = 0, pitch = 0 }

app.on("imu", function(_, roll, pitch, gx, gy, gz, ts_ms)
  -- 回调只保存最新状态，不在高频事件里执行网络或复杂绘制
  pose.roll = roll
  pose.pitch = pitch
end)
```

`roll`、`pitch` 是经过零点校正的角度；当前 `gx`、`gy`、`gz` 是预留值，通常为 0。退出时必须调用
`app.on("imu", nil)`。如果只需菜单选择，使用 `key` 会比自己重新实现阈值、回中和防抖更稳定。

## 3. 最小 App 包

本地建议按以下结构组织：

```text
tilt_demo/
└── package/
    ├── app.info
    ├── main.lua
    ├── main.png       # 推荐，非必需
    ├── info.html      # 推荐，非必需
    ├── assets/        # 图片、GIF、音频等
    ├── font/          # LVGL 字体
    └── modules/       # App 私有 .so，可选
```

部署时复制的是 `package/` **里面的内容**，设备上应为：

```text
/sd/apps/tilt_demo/app.info
/sd/apps/tilt_demo/main.lua
```

不要部署成 `/sd/apps/tilt_demo/package/main.lua`。

`app.info` 示例：

```ini
name = Tilt Demo
kind = app
entry = main.lua
icon = main.png
description = Tilt navigation demo
version = 0.1.0
```

## 4. 可直接改造的三选一示例

下面示例假定屏幕为 320×240。它把确认绑定到与当前 Launcher 相同的 `key.UP` 长事件，并用
`confirmed` 防止一次持续动作触发多次。

```lua
local APP_KEY = "APP_TILT_DEMO"
local old = rawget(_G, APP_KEY)
if old and old.stop then
  pcall(function() old.stop("reload") end)
end

local APP = { selected = 1, confirmed = false }
_G[APP_KEY] = APP

local root = lv_scr_act()
lv_obj_clean(root)
local STYLE = LV_PART_MAIN | LV_STATE_DEFAULT
lv_obj_set_style_bg_color(root, 0x101820, STYLE)
lv_obj_set_style_bg_opa(root, 255, STYLE)

local title = lv_label_create(root)
lv_label_set_text(title, "Tilt Demo")
lv_obj_set_style_text_color(title, 0xFFFFFF, STYLE)
lv_obj_set_style_text_font(title, LV_FONT_MONTSERRAT_20, STYLE)
lv_obj_align(title, LV_ALIGN_TOP_MID, 0, 24)

local value = lv_label_create(root)
lv_obj_set_style_text_font(value, LV_FONT_MONTSERRAT_20, STYLE)
lv_obj_align(value, LV_ALIGN_CENTER, 0, 0)

local hint = lv_label_create(root)
lv_label_set_text(hint, "LEFT / RIGHT   HOLD UP OK   HOME EXIT")
lv_obj_set_style_text_color(hint, 0x8296A8, STYLE)
lv_obj_set_style_text_font(hint, LV_FONT_MONTSERRAT_12, STYLE)
lv_obj_align(hint, LV_ALIGN_BOTTOM_MID, 0, -24)

local choices = { "CLOCK", "WEATHER", "PHOTOS" }
local function render(message)
  lv_label_set_text(value, message or ("<  " .. choices[APP.selected] .. "  >"))
  lv_obj_set_style_text_color(value, message and 0x5DE4C7 or 0xFFD166, STYLE)
end
render()

local function move(delta)
  APP.selected = ((APP.selected - 1 + delta) % #choices) + 1
  render()
end

key.on(key.LEFT, function(evt_type)
  if evt_type == key.START then move(-1) end
end)

key.on(key.RIGHT, function(evt_type)
  if evt_type == key.START then move(1) end
end)

key.on(key.UP, function(evt_type)
  if evt_type == key.LONG_START then
    APP.confirmed = false
  elseif evt_type == key.LONG_REPEAT and not APP.confirmed then
    APP.confirmed = true
    render("SELECTED: " .. choices[APP.selected])
  elseif evt_type == key.LONG_END then
    APP.confirmed = false
  end
end)

key.on(key.HOME, function(evt_type)
  if evt_type == key.SHORT then app.exit() end
end)

function APP.stop(reason)
  pcall(function() key.off() end)
  pcall(function() app.on("imu", nil) end)
  pcall(function() lv_obj_clean(root) end)
  if rawget(_G, APP_KEY) == APP then _G[APP_KEY] = nil end
end

APP.shutdown = APP.stop
```

真实项目还应在 `APP.stop()` 中停止并注销所有 `tmr`、关闭 socket/HTTPD，并释放用
`lv_font_load()` 加载的字体。回调中不要长时间阻塞。

## 5. 资源、网络和持久化

- 使用绝对设备路径，例如 `/sd/apps/tilt_demo/assets/card.png`；
- 图片使用 `lv_img_create()`、`lv_img_set_src()`，GIF 使用 LVGL GIF 绑定；
- 自定义字体用 `lv_font_load()`，退出时用 `lv_font_free()`；
- 小配置可用 `file.getcontents()` / `file.putcontents()`；
- 外部 JSON 用 `pcall(sjson.decode, text)` 防止错误数据终止 App；
- HTTP、MQTT、WebSocket 都应采用回调/定时器驱动，不要用循环等待响应；
- 前台 App 可使用完整 `wifi`；后台 Service 只提供受限的只读 Wi-Fi 能力。

具体接口分别查阅 [`README_LUA.md`](README_LUA.md) 和 [`README_LVGL.md`](README_LVGL.md)。

## 6. NES 仓库揭示的原生扩展方式

NES 模拟器无法只靠普通 Lua/LVGL 达到合适性能，因此它采用下列分层：

```text
Lua App（ROM 选择、BLE 手柄、生命周期）
    │ require(".../nes.so") / emu:set_input_mask(mask)
    ▼
nes.so（Lua API、任务、视频输出适配）
    ▼
C/C++ NES core（CPU、PPU、APU、mapper）
    ▼
Host ABI（SD、display、task、heap、time、Lua）
```

Lua 仍负责产品交互；`.so` 负责 CPU/PPU/APU 模拟和 RGB565 输出。NES 仓库支持的 mapper 为
0、1、2、3、4、7、15、69、226，当前 README 同时注明音频尚未接入、NES 2.0 ROM 不支持。

最小调用形态是：

```lua
local ok, nes_or_err = pcall(require, "/sd/modules/nes.so")
if not ok then
  print("load nes.so failed:", nes_or_err)
  return
end

local nes = nes_or_err
local emu, err = nes.create({
  rom = "/sd/nes/demo.nes",
  fps = 60,
  autorun = true,
  video = { x = 32, y = 0 },
})
if not emu then
  print("create failed:", err)
  return
end

emu:start()
emu:set_input_mask(nes.PAD_START)
```

### 6.1 必须注意的 ABI 不兼容风险

截至上述研究提交，NES 仓库自带 `include/module_abi.h` 的 ABI 值为 `0x00020002`，入口使用
`module_create_v1`；当前 App 仓库的 `README_HOST_ABI.md` 则记录固件 ABI 为 `0x00030000`，入口为
`module_create_v2` 和 resolver 模式。两者不能因为类型名字相似就视为二进制兼容。

所以不要直接假定从 NES 仓库编译出的 `nes.so` 能加载到任意现有固件。正确流程是：

1. 从目标设备对应的**固件源码**取得 `src/dynmod/module_abi.h`；
2. 比较版本、manifest 和 `module_create_*` 导出签名；
3. 让模块工程通过 `MODULE_ABI_DIR` 或 `CUBICLUA_ROOT` 使用这份头文件；
4. 如果主版本/入口变化，先迁移模块代码，不能只替换头文件强行编译；
5. 真机先测试 `pcall(require, path)`，确认加载和销毁，再运行高负载任务。

当前 ABI 的动态模块开发约定见 [`README_HOST_ABI.md`](README_HOST_ABI.md)。对普通 App，这一节可以跳过。

### 6.2 构建 NES 动态模块

需要 ESP-IDF、`espressif/elf_loader` 和与目标固件一致的 ABI。参考命令：

```bash
export CUBICLUA_ROOT=/path/to/firmware/source
idf.py set-target esp32s3
idf.py build
```

需要启用 `CONFIG_ELF_DYNAMIC_LOAD_SHARED_OBJECT=y`；构建产物为 `build/nes.so`。如果本地已有旧
`sdkconfig`，仅修改 `sdkconfig.defaults` 不一定生效，应通过 `menuconfig` 或检查生成配置确认。

NES 仓库 README 的旧部署示例把模块放在 `/sd/modules/nes.so`。本仓库当前 ABI 文档推荐 App 私有模块：

```text
/sd/apps/my_app/modules/nes.so
```

两种路径都是 Lua 代码约定，不是自动搜索规则；`require()` 路径必须与实际部署位置一致。仅单个 App 使用时
推荐私有目录，多个 App 共享时才考虑 `/sd/modules/`，并自行管理版本冲突。

## 7. 真机部署和调试

1. 在 Settings 中查看设备 IP，确保电脑和设备处于同一局域网；
2. 浏览器打开 `http://<设备IP>/devtools/`；
3. 先用 DevRun 验证 UI 和按键事件；
4. 创建 `/sd/apps/<app-id>/`，上传 `app.info`、`main.lua` 和资源；
5. 在 Launcher 触发重新扫描，或重启设备；
6. 若动作映射不确定，临时注册全量日志：

```lua
key.on(function(code, evt_type, ts_ms)
  print("key", code, evt_type, ts_ms)
end)
```

7. 若动态模块失败，依次确认绝对路径、ABI 版本、导出入口、目标芯片、动态加载配置和内存余量。

## 8. 发布前检查表

- [ ] `app.info` 的 `entry` 与真实文件名一致；
- [ ] 设备目录没有多余的 `package/` 层；
- [ ] 左右动作各只切换一次，长动作只确认一次；
- [ ] HOME 能退出，重复进入 App 不遗留旧回调或定时器；
- [ ] IMU、按键、网络断开和资源缺失时不会使 App 崩溃；
- [ ] 断网时展示可理解的状态，不在回调里阻塞；
- [ ] 字体、图片和模块使用设备上的绝对路径；
- [ ] `.so` 与目标固件 ABI 完全匹配，退出前停止 worker 并释放显示所有权；
- [ ] 在真机休眠/唤醒、重复启动和长时间运行场景下测试；
- [ ] 未把 ROM、密钥、Wi-Fi 密码或本机配置提交到仓库。

## 9. 进一步阅读

- [普通 App 速查](README.md)
- [Lua 模块接口](README_LUA.md)
- [LVGL Lua API](README_LVGL.md)
- [Host ABI 动态模块接口](README_HOST_ABI.md)
- [NES 动态模块源码](https://github.com/clocteck/holocubic-nes-esp32)
