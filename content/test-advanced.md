---
title: "Hugo 主题高级功能测试"
date: 2024-01-02T15:30:00+08:00
draft: false
categories: ["测试"]
tags: ["Hugo", "代码块", "图片", "表格"]
---

# Hugo 主题高级功能测试
本文用于测试主题对**图片**、**代码块**、**表格**、**脚注**等高级 Markdown 语法的支持。

## 图片测试
将一张测试图片放入 `static/images/` 目录，命名为 `test.jpg`，即可显示：

![测试图片](https://picsum.photos/800/400)
*图片描述：测试主题的图片居中、自适应宽度功能*

## 代码块测试
### Go 代码
```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, Hugo!") // 输出测试
}