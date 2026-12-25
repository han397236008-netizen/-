# -
制作基于 ESP32-S3 的经典网络收音机，最稳定、音质最好的方案是采用“ESP32-S3（推荐带 PSRAM 版本） + MAX98357A I2S 数字功放模块 + 喇叭 + 0.96寸 OLED 屏幕”的硬件架构，并配合开源的  [突显文字结束] ESP32-audioI2S 库实现。
一、 硬件清单与接线表
1. 所需硬件
• 主控板：ESP32-S3 开发板（建议选带 PSRAM 的版本，如 N16R8 或 N8R2，非 PSRAM 版也可运行但缓冲区较小）
• 音频解码与功放：MAX98357A I2S 音频放大器模块（无需额外解码芯片，自带 3W D类功放）
• 扬声器：4Ω 3W 小喇叭（直接焊在或插在 MAX98357A 的输出端子上）
• 显示屏（可选）：0.96寸 I2C OLED（SSD1306，用于显示当前电台名称与歌曲信息）
• 切换按键（可选）：轻触按键 1~2 个（用于切换频道/调节音量）
2. 接线对照表
模块名称
模块引脚
接 ESP32-S3 引脚
功能说明
MAX98357A 功放
VIN
5V（或 3.3V）
接 5V 音量更大、推力更足
￼
GND
GND
电源负极
￼
DIN
GPIO 5
I2S 音频数据线（SD）
￼
BCLK
GPIO 6
I2S 位时钟线（SCK）
￼
LRC
GPIO 7
I2S 左右声道时钟线（WS）
￼
GAIN / SD
悬空
默认 9dB 增益且常开工作，无需接线
0.96寸 OLED
VCC / GND
3.3V / GND
屏幕供电
￼
SDA / SCL
GPIO 8 / GPIO 9
I2C 数据线与时钟线
切台按键
一端 / 另一端
GPIO 10 / GND
按下触发低电平切换下一个电台
2. 接线对照表
导出到 Google 表格中
￼
二、 安装核心依赖库
在 Arduino IDE 中完成以下准备：
1. 安装音频解码库：打开 GitHub - schreibfaul1/ESP32-audioI2S，点击 Code -> Download ZIP 下载压缩包，然后在 Arduino IDE 顶部菜单选择 项目 -> 加载库 -> 添加 .ZIP 库 导入。
2. 安装屏幕库（在左侧“库管理”中直接搜索安装）：
• Adafruit SSD1306（关联安装 Adafruit GFX Library）
3. 开发板设置：在 工具 菜单中，将 PSRAM 选项开启（如 OPI PSRAM，若板子无 PSRAM 则选Disabled）。
￼
三、 完整可运行源码（支持切台与歌名解析）
代码内置了多个高稳定性网络电台流地址，开机自动播放，按下 GPIO 10 按键即可循环切换频道，并在 OLED 上实时显示当前电台与曲目信息。
cpp
#include <Arduino.h>
#include <WiFi.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include "Audio.h" // 来自 schreibfaul1/ESP32-audioI2S 库

// ================= 1. Wi-Fi 与电台配置 =================
const char* ssid = "你的WiFi名称"
;
const char* password = "你的WiFi密码"
;

// 电台列表（名称 + 音频流直链，支持 HTTP/HTTPS 的 MP3/AAC 流）
struct RadioStation
 {
  const char
* name;
  const char
* url;
};

RadioStation
 stations[] = {
  {
"SomaFM Groove Salad", "http://somafm.com"
},
  {
"SomaFM Drone Zone",   "http://somafm.com"
},
  {
"Linn Jazz UK",        "http://linn.co.uk"
},
  {
"China Classical",     "http://cnr.cn"} // 中国之声示例
};
const int totalStations = sizeof(stations) / sizeof(stations[0
]);
int currentStation = 0
;

// ================= 2. 引脚定义 =================
// I2S 音频引脚 (MAX98357A)
#define I2S_DOUT 5
#define I2S_BCLK 6
#define I2S_LRC  7

// OLED 屏幕引脚
#define OLED_SDA 8
#define OLED_SCL 9

// 切台按键引脚
#define BTN_NEXT 10

Audio audio
;
Adafruit_SSD1306 display(128, 64, &Wire, -1
);

String currentTitle = "Connecting..."
;
unsigned long lastBtnTime = 0
;

void setup
() {
  Serial.begin(
115200
);
  pinMode(
BTN_NEXT, INPUT_PULLUP); // 启用内部上拉电阻

  // 初始化 OLED
  Wire.begin(
OLED_SDA, OLED_SCL
);
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C
)) {
    Serial.println(
"OLED 初始化失败"
);
  }
  updateScreen(
"WiFi Connecting...", ""
);

  // 连接 Wi-Fi
  WiFi.begin(ssid, password);
  while
 (WiFi.status() != WL_CONNECTED) {
    delay(
500
);
    Serial.print(
"."
);
  }
  Serial.println(
"\nWiFi 连接成功！"
);

  // 初始化 I2S 音频输出
  audio.setPinout(I2S_BCLK, I2S_LRC, I2S_DOUT
);
  audio.setVolume(14); // 音量范围 0~21（建议设为 12~16，过大易破音）

  // 播放第一个电台
  playStation(
currentStation
);
}

void loop
() {
  // 必须高频调用 audio.loop() 维持音频流解码不中断
  audio
.loop();

  // 检测切台按键（带 300ms 防抖）
  if (digitalRead(BTN_NEXT) == LOW && (millis() - lastBtnTime > 300
)) {
    lastBtnTime
 = millis();
    currentStation = (currentStation + 1) % totalStations
;
    playStation(
currentStation
);
  }
}

// 切换并播放指定频道
void playStation(int index
) {
  Serial.printf(
"正在切换电台 [%d]: %s\n", index + 1, stations[index
].name);
  currentTitle = "Buffering..."
;
  updateScreen(stations[
index].name, currentTitle
);

  audio
.stopSong();
  audio.connecttohost(stations[index
].url);
}

// 刷新 OLED 显示
void updateScreen(String stationName, String songTitle
) {
  display
.clearDisplay();
  display.setTextColor(SSD1306_WHITE
);

  // 顶部电台编号与名称
  display.setTextSize(1
);
  display.setCursor(0, 0
);
  display.printf("FM [%d/%d]", currentStation + 1, totalStations
);
  display.drawLine(0, 11, 128, 11, SSD1306_WHITE
);

  display.setCursor(0, 16
);
  display.println(stationName
);

  // 底部正在播放的曲目信息
  display.drawLine(0, 36, 128, 36, SSD1306_WHITE
);
  display.setCursor(0, 41
);
  display.println(songTitle
);

  display
.display();
}

// ================= ESP32-audioI2S 回调函数 =================
// 自动解析电台推送的当前歌曲名称（ICY Metadata）
void audio_showstreamtitle(const char
 *info) {
  Serial.print(
"正在播放: "
);
  Serial.println(info);
  currentTitle
 = String(info);
  updateScreen(stations[
currentStation].name, currentTitle
);
}
