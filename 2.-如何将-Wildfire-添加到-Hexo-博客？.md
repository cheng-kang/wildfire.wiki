## 前言
本文使用的主题是 [cactus-dark](https://github.com/probberechts/cactus-dark)。

你还可以参考以下文章：

1. [《在Hexo.NexT主题中部署Wildfire评论系统》—— Mr. Liao](http://mrliao.cn/2017/12/25/%E5%9C%A8Hexo.NexT%E4%B8%BB%E9%A2%98%E4%B8%AD%E9%83%A8%E7%BD%B2Wildfire%E8%AF%84%E8%AE%BA%E7%B3%BB%E7%BB%9F/)

## 正文
简单来说就是将 Wildfire 对应的 HTML 标签和 JavaScript 添加到你的 Hexo 主题的源码中。

以下是我个人博客的示例，我用的主题是 [cactus-dark](https://github.com/probberechts/cactus-dark)：

### 1. 添加 Wildfire HTML 元素到源码中

```html
<div class="wildfire_thread"></div>
```

![](https://cdn.rawgit.com/cheng-kang/wildfire/a7700fb2/resources/screenshots/add-wildfire-to-hexo1.png)

### 2. 添加 Wildfire JavaScript 到源码中

```html
<script>
  // 你可以自定义一些配置
  //
  // databaseProvider: 必须为 'wilddog' 或者 'firebase'
  // databaseConfig: 请从你的数据库控制台复制过来。
  // pageURL(可选): 默认为当前页面的 URL。
  // pageTitle(可选): 默认为当前页面的 title。
  // theme(可选): 'light'（默认）或者 'dark'。
  // locale(可选): 'en'（默认）或者 'zh-CN'
  // defaultAvatarURL(可选): 默认头像是一个可爱的消防员 :-D
  var wildfireConfig = () => ({
    databaseProvider: 'firebase',
    databaseConfig: {
        apiKey: "AIzaSyA962a46AZyKFhyhEvBy3L2sjaNmwN5a2Q",
        authDomain: "chengkang-me.firebaseapp.com",
        databaseURL: "https://chengkang-me.firebaseio.com",
        projectId: "chengkang-me",
        storageBucket: "chengkang-me.appspot.com",
        messagingSenderId: "1040071529318"
    },
    theme: 'dark',
    locale: 'zh-CN',
    defaultAvatarURL: 'https://image.flaticon.com/icons/svg/621/621863.svg'
  })
</script>
<script src="https://unpkg.com/wildfire/dist/wildfire.auto.js"></script>
```

> 注意： JavaScript 应放在 HTML 元素后面。

![](https://cdn.rawgit.com/cheng-kang/wildfire/a7700fb2/resources/screenshots/add-wildfire-to-hexo2.png)

### 完成了

现在你可以重新 `hexo g && hexo d` 了！

如果有问题可以发消息给我们。