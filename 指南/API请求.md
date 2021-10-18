### 直接使用axios
`api.js export`中添加了`axios`, 建议不必再修改`api.js`文件中的`MODLES`或新增请求方法(容易引起合并冲突)，可直接使用`this.$http.axios`发起请求：
```vue
// getPage\getList等公共接口方法，传递路径前缀(如ms_url)调用
this.$http.getList(`${this.$http.ms_url}standardUph`, formParams)
.then((response) => {
    this.list = response.DATA;
});
// 以saveRouteFlow接口为例，直接使用axios调用：
this.$http.axios.post(`${this.$http.mes_url}mesRoute/saveRouteFlow`, data).then(res=>{})

```

### POST方法实现excel导出
对于参数中存在`textarea`多行输入的导出接口，因为GET方法存在内容长度限制，所以建议使用POST方法实现导出，请求时设置`responseType: 'blob'`, 获取数据后利用`<a>`实现下载导出，示例如下：
```md
// template
<a id="aExport" href="#" target="_blank" class="hide"></a>
// js
this.$http.axios.post(`${this.$http.mes_url}mesTraceabilityReport/exportNew`,formParams,{
        responseType: 'blob'
      }).then(res=>{
          const blob = new Blob([res])
          let $a = document.getElementById("aExport")
          $a.download = 'traceability报表.xlsx'
          $a.href = URL.createObjectURL(blob)
          $a.click()
          URL.revokeObjectURL($a.href);
      })
```

### async/await
使用`async/await`语法糖，可同步方式写异步调用，示例：
```js
async function login(){
    let res1 = await this.$http.login();
    // 如果报错，后面不会执行
    console.log(res1);
    let res2 = await this.$http.getConfig();
    console.log(res2);
}
```

### axios创建实例
ref: <http://www.axios-js.com/zh-cn/docs/#创建实例>

```js
import axios from 'axios'
const axiosIns = axios.create({
  baseURL: '/',
  headers: {'Content-Type': 'application/json'}
})
axiosIns.post().then()
```

### ~~Mock Dev~~
**已弃用，后端开发人员直接修改`api.js`中`baseUrl`为本地开发端口即可**

**前端开发人员可参考`views/report/uphHoursReport.vue`中的`getMockFile`函数使用模拟接口数据调试**

In file `app.js`:
- Development: set `mock` to `true`
- Production: set `mock` to `false`

`mock`数据位于`public/mock`文件夹下，默认文件名称为其对应接口名称的后两级，比如`user/api/login`接口的模拟数据文件名为`api_login`

### change baseUrl

when `mock` is set to `false`, you can set baseUrl in login page with query `baseUrl`. 

example: `http://localhost:8080/mes3/login?baseUrl=http://localhost:10001/`

### ~~set model as a specific url~~
已弃用，请参考[直接使用axios](### 直接使用axios)

当多个接口路径共用一个子路径名称时，可设置`model`参数，比如基础数据的增删改查接口，其他情况可不用`model`参数。
原先项目对`model`进行了限制，但限制增加了复杂度并减少了灵活性，所以自[commit](711ced071cdb415d59ecd20fd9252ab799b2a88e)起基础数据的增删改查接口不再对`model`进行校验

for example: 
```js
// api.js
getList(model, data) {
    data = data || {}
    let url = model.includes('/')?model:mes_url+model;
    let promise = axios.post(`${url}/getList`, data);
    return promise;
}
// model as a specific url in *.vue
this.$http.getList("http://10.12.6.188:10000/api/vm/bydBdFactory/", formParams)
.then((response) => {
    this.list = response.DATA;
});
// model not included in MODLES
this.$http.getList("api/vm/bydBdFactory", formParams)
.then((response) => {
    this.list = response.DATA;
});
```

### ~~no model param~~
已弃用，请参考[直接使用axios](#直接使用axios)

接口（最后一级）子路径唯一（不会重复）时，使用子路径名作为函数名即可，可使用统一路径前缀`mes_url`

for example:
```js
//path: mes/api/mesRoute/saveRouteFlow
//无须设置model参数或在MODELS中添加mesRoute
saveRouteFlow(data){
    let promise = axios.post(`${mes_url}mesRoute/saveRouteFlow`, data);
    return promise;
}
```
