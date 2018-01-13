## 前言
目前已知的Hexo采用的主题模板主要有三种：`swig`、`ejs`和`jade(pug)`。
在这三种主题模板中添加`wildfire`的方法大都大同小异，下面来依次介绍。

### 1. swig模板：以[Next.Mist](https://github.com/iissnan/hexo-theme-next)为例

请参考这篇文章：[《在Hexo.NexT主题中部署Wildfire评论系统》—— Mr. Liao](http://mrliao.cn/2017/12/25/%E5%9C%A8Hexo.NexT%E4%B8%BB%E9%A2%98%E4%B8%AD%E9%83%A8%E7%BD%B2Wildfire%E8%AF%84%E8%AE%BA%E7%B3%BB%E7%BB%9F/) 

---

### 2. ejs模板：以[cactus-dark](https://github.com/probberechts/cactus-dark)为例
简单来说就是将 Wildfire 对应的 HTML 标签和 JavaScript 添加到你的 Hexo 主题的源码中。

#### 2-1. 添加 Wildfire HTML 元素到源码中

```html
<div class="wildfire_thread"></div>
```

![](https://cdn.rawgit.com/cheng-kang/wildfire/a7700fb2/resources/screenshots/add-wildfire-to-hexo1.png)

#### 2-2. 添加 Wildfire JavaScript 到源码中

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

#### 2-3. 完成部署
保存执行修改的文件，然后执行`hexo g && hexo d` 完成部署

---

### 3. jade(pug)模板：以[maupassant](https://github.com/tufu9441/maupassant-hexo)为例
你可以像上面`ejs`的方法那样直接在页面中修改，或者用下面的更正式的方法来设置。
#### 3-1. 修改模板文件
打开`themes/maupassant/layout/_partial/comments.pug`文件，在文件结尾添加下面内容，注意要保持代码的缩进等级不变：
```
if theme.wildfire.enable == true
    div.wildfire_thread
    script.
        var _datebase = '#{ theme.wildfire.database_provider }'
        var _config = {}
        if (_database = 'wilddog') {
            _config.siteId = '#{ theme.wildfire.site_id }'
        } else if (_database = 'firebase'){
            _config.apiKey = '#{ theme.wildfire.api_key }'
            _config.authDomain = '#{ theme.wildfire.auth_domain }'
            _config.databaseURL = '#{ theme.wildfire.database_url }'
            _config.projectId = '#{ theme.wildfire.project_id }'
            _config.storageBucket = '#{ theme.wildfire.storage_bucket }'
            _config.messagingSenderId = '#{ theme.wildfire.messaging_sender_id }'
        }
        var wildfireConfig = () => ({
            databaseProvider: _datebase,
            databaseConfig: _config,
            theme: '#{ theme.wildfire.theme }',
            locale: '#{ theme.wildfire.locale }'
        })
    script(src='https://unpkg.com/wildfire@0.3.8/dist/wildfire.auto.js')
```
#### 3-2. 添加主题配置项
打开文件`themes/maupassant/_config.yml`，在合适的位置（比如文件结尾处）添加下面的配置。根据你的数据库类型，选择不同的配置项，并将下面的字段值修改为你自己的值：
```
# Wildfire 配置项
wildfire:
  # 开启Wildfire支持
  enable: true
  # 主题颜色，目前可选值为light/dark两种，默认为light
  theme: light
  # 系统语言，目前可选值为en/zh-CN两种，默认为en
  locale: zh-CN

  # Wilddog配置
  database_provider: wilddog
  site_id: your_siteId

  ## Firebase配置
  # database_provider: firebase
  # api_key: your_apiKey
  # auth_domain: your_authDomain
  # database_url: your_databaseURL
  # project_id: your_projectId
  # storage_bucket: your_storageBucket
  # messaging_sender_id: your_messagingSenderId
```
比如你使用的是`wilddog`数据库，那么你的配置应该是下面这样的：
```
wildfire:
  enable: true
  theme: light
  locale: zh-CN

  database_provider: wilddog
  site_id: your_siteId
```
如果是`firebase`则是类似于下面的样子：
```
wildfire:
  enable: true
  theme: light
  locale: zh-CN

  database_provider: firebase
  api_key: your_apiKey
  auth_domain: your_authDomain
  database_url: your_databaseURL
  project_id: your_projectId
  storage_bucket: your_storageBucket
  messaging_sender_id: your_messagingSenderId
```

#### 3-4. 完成部署
保存执行修改的文件，然后执行`hexo g && hexo d` 完成部署

---

### 4. 其他问题
如果有其他相关的问题可以发消息给我们，我们会在这里更新出常见问题的解决办法。

#### 4-1. 样式覆盖问题
有些`Hexo`主题中会有一些全局的特殊样式，因此会让`wildfire`的部分组件的样式出现异常，如果你发现了你的`wildfire`的显示异常了，你可以在[#11](https://github.com/cheng-kang/wildfire/issues/11)中提出，我们会对其进行修补。当然你也可以在模板文件中添加一个自定义样式，类似于下面的样子：
```
/* wildfire_thread 是wildfire的外层包裹，因此你的选择器的最外面一定要包含这个类名 */

.wildfire_thread a {
    border-bottom: none
}
```
当然，我们对`wildfire`的所有样式都做了局部化处理，因此你可以完全放心的使用它，而不必担心`wildfire`会污染您的站点页面的样式。
