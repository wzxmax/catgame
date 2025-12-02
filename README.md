#  猫咪消消乐游戏

一个精美的三消游戏，以可爱的猫咪为主题，带有木纹风格的界面和音效系统。

##  特性

-  经典三消玩法：交换相邻图标，消除三个或更多相同图标
-  5种可爱的猫咪图标：草莓猫、水晶猫、橘子猫、四叶草猫、水滴猫
-  精美的木纹风格界面设计
-  完整的音效系统：
  - 点击图标时播放单声"喵"
  - 消除匹配时播放两声"喵喵"
-  倒计时模式：90秒内尽可能获得高分
-  响应式设计，支持桌面和移动设备

##  快速开始

1. 克隆仓库：
` ash
git clone https://github.com/wzxmax/maomaogame.git
cd maomaogame
` 

2. 直接在浏览器中打开 index.html 即可开始游戏！

##  游戏规则

1. 点击一个图标选中它
2. 点击相邻的图标进行交换
3. 如果交换后形成三个或更多相同图标的连线（横向或纵向），它们会被消除
4. 消除后，上方的图标会下落，顶部会生成新图标
5. 在90秒内尽可能获得高分！

##  音效说明

游戏内置了自动合成的猫叫声，无需额外文件即可使用。

如果你想使用真实的猫叫声音频文件：
1. 在 ssets/sounds/ 文件夹中放置音频文件
2. 命名为：meow1.mp3、meow2.mp3、meow3.mp3
3. 支持格式：MP3、WAV、OGG

##  项目结构

` 
maomaogame/
 index.html          # 主游戏文件
 assets/
    sounds/        # 音效文件夹（可选）
    cat_strawberry.png
    cat_crystal.png
    cat_orange.png
    cat_clover.png
    cat_water.png
 README.md
` 

##  技术栈

- 纯 HTML/CSS/JavaScript
- Web Audio API（音效合成）
- CSS3 动画和过渡效果

##  许可证

MIT License

##  作者

wzxmax

---

享受游戏吧！
