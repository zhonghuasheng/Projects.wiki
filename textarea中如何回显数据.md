<textarea value=”${value}”></textarea>  
如果这样接受数据，那么在前台可能接受不到
因为前台在你接受的内容后面会加上
" style="visibility: hidden; display: none;">

因此jsp页面textarea获取后台数据不要直接在<textarea value=””></textarea>的value属性中获取

解决方案：
在该标签中间获取<textarea>${value}</textarea>
