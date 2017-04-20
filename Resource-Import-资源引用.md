## `JS` 文件内的资源引用

`js` 文件是 `webpack` 的天然入口，因此许多资源的搜索路径，都随 `webpack` 自身的 `resolve` 配置。而且 `js` 中能够引用几乎任何资源，只要有合适的 `loader` 进行解析。有一点要注意的是，如果想 `webpack` 按着 `resolve.modules` 配置的路径逐一搜索，直到搜索到为止，可以如一引用资源：

```javascript
import Lib from 'page/index/components/nav';
```

## `CSS` 文件内的资源引用

`css` 既可以遵循 `webpack` 自身的 `resolve` 配置，也可以在相关的样式 `loader` 里对搜索路径进行重写（详请各个样式 `loader` 的文档），比如 `less-loader` 会有这样的参数配置：

```javascript
options: {
    paths: [
        'project/path/src',
        "node_modules"
    ]
}
```

如果想 `webpack` 按着 `resolve.modules` 配置的路径逐一搜索，直到搜索到为止，可以如一引用资源：

```css
@import "~btn.less"; 
```

