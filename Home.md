# 开发指南

## 约定

### 变量使用

```js
this.globalData = {
    avatarUrl: wx.getStorageSync('avatarUrl'),
    nickName: wx.getStorageSync('nickName'),
    hasUserInfo: wx.getStorageSync('hasUserInfo'),
    openid: wx.getStorageSync('openid'),
    score: wx.getStorageSync('score'),
}
```

目前所使用的全局变量有以上这些，如果有需要修改，请于群上告知。

每个页面需要用到的变量必须在 `Page` 后第一个 `data` 对象中列出 [具体使用方法示例](https://github.com/JLUZHAnalytica/RunQuiz/blob/eaabd24ba70f2c3e4fe60c04246fcef112c4dcdb/miniprogram/pages/index/index.js#L5)

每个页面均可在使用 `const app = getApp()` 后，使用如下的代码将全局变量放入本页面的变量，减少使用变量的长度

```js
this.setData({
    nickName: app.globalData.nickName,
    avatarUrl: app.globalData.avatarUrl,
    openid: app.globalData.openid,
    hasUserInfo: true,
})
```

### 用户信息获取

在除了主页面外的所有场景，有关用户身份的任何信息都应当通过全局变量获取。（因为在主页面获取后都已经存入全局变量）

### 提交代码规范

请每个页面的负责人为自己的页面创建一个分支，当页面完成后进行 Pull Request。
