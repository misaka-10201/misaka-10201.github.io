---
title: "小麦岛的明信片｜Aurora Studio Markdown 发布测试"
abbrlink: "a63d29f4bc72"
date: 2026-12-29T08:02:14Z
categories: ["随笔"]
tags: ["Markdown","Aurora Studio","摄影"]
cover: "https:\/\/raw.githubusercontent.com\/misaka-10201\/img\/main\/QingDao-12.jpg"
---
翻到小麦岛那张照片时，忽然想给旧相册添一页。今天用 **Aurora Studio** 写一张海边明信片，顺便看看 Markdown 从手机走到博客，能保留多少细节。

## 第一站，青岛小麦岛

![青岛小麦岛上的灵梦](https://raw.githubusercontent.com/misaka-10201/img/main/QingDao-12.jpg)

这张照片出自[博客首页](https://aurora.love/)里的旧文《在青岛小麦岛上四处张望的灵梦》。给它换一行图注，试试 *斜体* 的效果。

> 风先翻过山坡，才想起来，还有一封信没寄。
>
> —— 写给下一次出门的自己

### 下次想拍的三个镜头

1. 用广角把小路和海面一起留在画面里。
2. 蹲低一点，让草叶挡住一小块天空。
3. 等到路灯亮起，再回头拍一张。

### 相机包里有什么

- 相机和一支变焦镜头
  - 备用电池
  - 空白存储卡
- 擦镜布和一瓶水
- ~~沉甸甸的三脚架~~ 今天想轻装出发

## 一张取景备忘表

| 时刻 | 想留下的细节 | 参考焦距 |
| :--- | :---: | ---: |
| 午后 | 小路的弧线 | 24 mm |
| 日落前 | 人物的轮廓 | 50 mm |
| 蓝调时刻 | 远处第一盏灯 | 120 mm |

焦距只是起点。站在同一个位置，试着从 `24 mm` 拧到 `120 mm`，看看画面里最后留下了什么。

## 给照片起个名字

用几行 Swift 给相册里的照片编号，第一张就叫 `xiaomaidao-01.jpg`。

```swift
import Foundation

for index in 1...3 {
    let name = String(format: "xiaomaidao-%02d.jpg", index)
    print(name)
}
```

---

### 发出这张明信片之前

- [x] 选一张旧照片
- [x] 写好图注和拍摄计划
- [ ] 下次去海边，补一张蓝调时刻的照片

最后留一个小彩蛋。写下 `**海风**`，去掉反引号，就能看见 **海风**。