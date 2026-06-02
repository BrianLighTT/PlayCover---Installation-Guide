# PlayCover---Installation-Guide
M系列 Mac 安装运行iOS洛克王国详细教程
---
###5分钟视频教程：[M系列Mac玩洛克王国完美配置教程](https://www.bilibili.com/video/BV1baXaBKEsK/?spm_id_from=333.1387.homepage.video_card.click&vd_source=9199812701c242cd2af761149fc7a02b)

### 1.下载最新Playcover
https://nightly.link/playcover/playcover/workflows/2.nightly_release/develop?status=completed
---
### 2.下载洛克王国IPA
https://decrypt.day/app/id6478654994
---
### 3.双击打开Playcover显示无法打开
设置-隐私与安全性-下拉找到安全性-点击仍要打开

---
### 4.手动将洛克王国IPA拖入Playcover
---
### 5.设置洛克王国
单击！单击选中洛克王国-点击齿轮-设置绕过，杂项      (根据截图来设置)
<img width="519" height="344" alt="截屏2026-06-02 上午9 23 56" src="https://github.com/user-attachments/assets/cc61298b-e711-4c26-83e8-dc834284298d" />
<img width="524" height="348" alt="截屏2026-06-02 上午9 24 04" src="https://github.com/user-attachments/assets/98b960ca-027c-4de7-ad70-1834a70b3db9" />
---
### 6. 初始化失败
如果打开游戏闪退，初始化失败，打开 terminal(终端) 直接输入下方代码：
$USER不用改
```bash
rm -rf /Users/$USER/Library/Containers/com.tencent.nrc/Data/Documents/Users/$USER/Library/Containers/com.tencent.nrc/Data && ln -sf /Users/$USER/Library/Containers/com.tencent.nrc/Data /Users/$USER/Library/Containers/com.tencent.nrc/Data/Documents/Users/$USER/Library/Containers/com.tencent.nrc/Data

```

---
### 7.常见问题and解决方法
Playcover的原理是在Mac上使用iPhone或iPad          而非MuMu模拟器之类的 或者云游戏
所以不会有封号问题

- 运行游戏时 尽量关闭其他没用的应用 减少切屏 这是台Mac 不是游戏本 能跑起来就很不错了
- 登陆提示区域未开通。。。。。  。关闭日区美区vpn
- ipa下载特别慢。。。。。。。。。是正常，网络问题 可能开vpn有帮助
- 微信QQ登陆。。。。。。。。   。只能屏幕右边扫码登陆
- 键盘映射失灵。。。。。 。。。。每次重新打开游戏需要commend+K两次
- Github进不去。。。。 。。。。。网站需要vpn
- ipa不让免费下载。。。。   。。。关闭你自己的广告拦截器
- 已经玩上了 但第二天闪退。    。。只能全部删除 重新安装一遍
- 帧率低 。。。。。。。。。。。。游戏内更改帧率
- 初始化失败。。。。。 。。。。。第6步or问AI
- 点击微信扫码登陆无反应。。。 。双指点击and勾选setting.toggle.blockSleepSpamming 还不行就添加一个键盘映射
- 闪退问题。。。。。。。。。。。不清楚 大概率是电脑打开太多应用导致闪崩(问ai)

其余问题请问AI解决

---
###其他视频教程
[洛克王国更新](https://www.bilibili.com/video/BV1KzLb6PEvS/?spm_id_from=333.1387.homepage.video_card.click&vd_source=9199812701c242cd2af761149fc7a02b)
[跳过着色器](https://www.bilibili.com/video/BV1WvLe63Ecv/?spm_id_from=333.1387.homepage.video_card.click&vd_source=9199812701c242cd2af761149fc7a02b)

---

### ## 贡献者与鸣谢 (Contributors)
* 非常感谢b站up主: 涙の軌跡  uid: 240665  以及 GitHub@riverfjs提供的思路与技术支持！
* 感谢所有提出反馈的小洛克
