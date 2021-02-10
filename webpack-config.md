### HtmlWebpackPlugin
> for html template support
```
const HtmlWebpackPlugin = require('html-webpack-plugin')
...
new HtmlWebpackPlugin({
      template: './src/index.html',
    })
```

### mode
`const mode = process.env.NODE_ENV || 'development'`
> NODE_ENV default to development unless told production in script