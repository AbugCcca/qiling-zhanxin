# 启灵占心

一个纯前端的中文占卜网站，不需要服务器，也不需要构建工具，放到任何静态网站托管上就能用。

- **塔罗**：8 种牌阵（含十字、六芒星、凯尔特十字），78 张经典韦特牌原画，正逆位解读，抽牌记录，牌义大全
- **雷诺曼**：36 张手绘线描小牌，单张、三张、五张、九宫格和 36 张大桌牌阵，相邻牌组合解读
- **六壬**：小六壬掌诀、大六壬天地盘与四课三传
- **梅花**：梅花易数，支持时间、数字、汉字三种起卦

四个板块各有一套配色：塔罗蓝紫星夜、雷诺曼深海蓝配银、六壬墨黑鎏金、梅花宣纸梅红。

## 文件结构

```
index.html   整个网站（样式和脚本都在里面）
cards/       78 张塔罗牌图（m00–m21 大阿卡纳，w/c/s/p 01–14 分别是权杖、圣杯、宝剑、星币）
deco/        星月装饰纹样
.nojekyll    让 GitHub Pages 原样发布文件
```

## 发布到 GitHub Pages

1. 在 GitHub 上新建一个仓库，比如叫 `qiling-zhanxin`，设为 Public。
2. 把这个文件夹里的所有文件上传到仓库根目录（网页上点 Add file → Upload files 拖进去，或用下面的命令）：

   ```bash
   cd qiling-zhanxin
   git init
   git add .
   git commit -m "启灵占心 初版"
   git branch -M main
   git remote add origin https://github.com/你的用户名/qiling-zhanxin.git
   git push -u origin main
   ```

3. 打开仓库的 **Settings → Pages**，Source 选 **Deploy from a branch**，分支选 `main`，目录选 `/ (root)`，保存。
4. 等一两分钟，网站会出现在 `https://你的用户名.github.io/qiling-zhanxin/`。

以后改了文件，重新 push 就会自动更新。

### 用自己的域名

在 Settings → Pages 的 Custom domain 里填入域名，再到域名服务商那里加一条 CNAME 记录指向 `你的用户名.github.io`。

## 发布到 Vercel（可选）

如果之后要加 AI 解读的后端，Vercel 更方便：登录 vercel.com，Import 这个 GitHub 仓库，Framework 选 Other，直接 Deploy 即可。

## 直达链接

在网址后面加上这些后缀，可以直接打开对应页面：

| 后缀 | 页面 |
|---|---|
| `#draw` | 塔罗抽牌（默认） |
| `#cards` | 塔罗牌义大全 |
| `#lenormand` | 雷诺曼抽牌 |
| `#lcards` | 雷诺曼牌义 |
| `#xlr` | 小六壬 |
| `#dlr` | 大六壬 |
| `#meihua` | 梅花易数 |

## 在本地预览

直接双击 `index.html` 也能打开。用本地服务器预览更接近线上效果：

```bash
cd qiling-zhanxin
python3 -m http.server 8000
# 然后浏览器打开 http://localhost:8000
```

## 外部依赖

网页运行时会从 CDN 加载这些资源，需要联网：

- 字体：Google Fonts（Noto Serif SC、Noto Sans SC、Ma Shan Zheng）
- 农历与干支：[lunar-javascript](https://github.com/6tail/lunar-javascript) 1.7.7，MIT 许可
- 汉字笔画：[cnchar](https://github.com/theajack/cnchar) 3.2.6，MIT 许可

> 国内部分网络访问 Google Fonts 和 jsDelivr 可能较慢。如果主要面向国内用户，可以把这些文件下载下来放进仓库，或换成国内 CDN。

## 素材来源

- **塔罗牌图**：Pamela Colman Smith 1909 年绘制的韦特塔罗原版扫描，来自 [tarot-json](https://github.com/metabismuth/tarot-json) 整理的公版扫描（该项目代码为 MIT 许可）。原画在美国属公版；画师于 1951 年去世，在大多数采用“作者去世后 70 年”规则的国家和地区也已进入公版。
  - 注意：“Rider-Waite”是 U.S. Games Systems 的注册商标，宣传时建议称“经典韦特牌”，不要使用这个名称。
  - 1971 年以后重新上色的版本仍受版权保护，正式商用前请再次核实图源。
- **雷诺曼牌面**：网页内用 SVG 手绘的原创线描图案。
- **装饰纹样**（`deco/`）：站长自制。
- **牌义、断语等文字**：原创，仅供娱乐与自我觉察参考。

## 免责声明

本网站的占卜结果仅供娱乐与自我觉察，不构成医疗、法律、财务或其他专业建议。
