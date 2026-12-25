# 爱笑的眼睛 · 手型模拟练琴

根据《爱笑的眼睛》简谱制作的网页版钢琴手型模拟练琴应用：深色舞台、发光琴键、半透明双手手型、节拍播放与跟弹练习。

## 在线体验

部署到 GitHub Pages 后，打开：

```
https://<你的 GitHub 用户名>.github.io/piano-hand-studio/
```

可直接在电脑、iPad、手机的浏览器里使用，也可在 iPad Safari 里「添加到主屏幕」全屏运行。

## 功能

- **乐谱**：47 小节简谱（前奏、主歌×2、副歌×2、间奏、尾声、尾奏），1 = A，4/4 拍，默认 76 BPM；右上角可切换查看原谱照片。
- **手型模拟**：右手冰蓝、左手暖橙的半透明双手，手指落在正在发声的琴键上，指法数字 1–5 标在键上。
- **播放控制**：播放/暂停、上/下一小节、进度拖动、速度 30–180、音量、节拍器、循环当前段落。
- **跟弹模式**：等待你按对高亮琴键才前进，按错会提示；同一拍点过即算按下，无需同时按住多个键。
- **声音**：通过 HTTP 访问时加载真实钢琴采样（`assets/samples`，30 个 mp3），失败或本地直接打开时自动回退到内置合成音色。

## 电脑键盘映射

`A S D F G H J K L ; '` 为一组白键（`W E T Y U O P` 为黑键），空格播放/暂停，←/→ 切换小节，Home 回到开头。

## 本地运行

```bash
# 方式一：直接双击 index.html（单文件，所有代码与样式内嵌）
# 方式二：起一个本地服务（推荐，可加载真实钢琴采样）
node serve.js 8080
# 浏览器打开 http://127.0.0.1:8080/
```

Windows 下也可双击 `启动iPad服务.bat`，同一 Wi-Fi 下的 iPad 访问窗口中显示的 `http://<局域网IP>:8080/`。

## 目录说明

| 文件 | 说明 |
| --- | --- |
| `index.html` | 单文件版本（由 `build.js` 打包生成，CSS/JS 内嵌，含预渲染的乐谱与琴键） |
| `index.source.html` | 源模板（引用外部 css/js，便于开发） |
| `css/style.css` | 样式 |
| `js/score.js` | 乐谱数据：右手旋律 `r`、和弦 `c`，可按小节修改 |
| `js/engine.js` | WebAudio 音频引擎（采样播放 + 合成音兜底） |
| `js/hands.js` | Canvas 双手手型渲染 |
| `js/app.js` | 界面、播放时钟、跟弹逻辑 |
| `assets/samples/` | 钢琴采样（Salamander Grand Piano，CC-BY 3.0，Alexander Holm） |
| `assets/sheet-original.jpg` | 原谱照片 |
| `build.js` | 打包脚本：`node build.js` |
| `serve.js` | 局域网静态服务器 |

## 乐谱说明

- 右手旋律与和弦来自用户提供的《爱笑的眼睛》简谱照片整理。
- 左手伴奏**不是原谱逐音记录**，而是由谱面和弦标记（①、④、⑤、⑥m 等）自动生成的分解和弦。

## 许可

代码可自由使用；`assets/samples` 中的钢琴采样来自 [Salamander Grand Piano](https://archive.org/details/SalamanderGrandPianoV3)（CC-BY 3.0，Alexander Holm）。
