出处：http://jingyan.baidu.com/article/414eccf61739c66b431f0ace.html
```java  
<html>

<head><title>Simple jsp page</title>

    <style type="text/css">

<!--

#div1 {

 position:absolute;

 left:338px;

 top:91px;

 width:446px;

 height:294px;

 z-index:1;

 border:solid #7A7A7A 4px; 

}

</style>

<script

src="http://ajax.googleapis.com/ajax/libs/jquery/1.8.3/jquery.min.js"></script>

    <script type="text/javascript">

        $(function(){

           $("#div1").hide(); //先让div隐藏

            $("#span1").click(function(){

                  $("#div1").fadeIn("slow");//淡入淡出效果 显示div

            });

            $("#span2").click(function(){

                     $("#div1").fadeOut("slow");//淡入淡出效果 隐藏div

            })

        });

    </script>

</head>

<body>

1个简单弹出div的小例子 页面不是很美观 效果达到了<p/><p/><p/><p/><p/><p/>

<span style="cursor:pointer" id="span1">点我弹出div</span>

 <div id="div1">

   <div align="right" style="background-color:#CDCDCD;"><span id="span2" style="cursor:pointer">关闭</span>

   </div>

   <p><p>

<form>

username:<input  type="text"/><p />

age:<input  type="text"/><p />

<input  type="submit" value="submit"/><br />

</form>

</div>

</body>

</html>
```
改进版
```java 
 $("#div1").hide(); //先让div隐藏

      $("#username").blur(function(){          //失去焦点事件
       if($("#username").val()=="")return;
       $.ajax({
                 type: "POST",                                                  //提交方式
                 contentType: "application/json; charset=utf-8",                //内容类型
                 dataType: "json",                                              //类型
                 url: "${ctx}/pages/ZzglMangers/judgMentUser.do",                //提交的页面，方法名
                 data: "parameter", 
                 async : false,                                            //参数，如果没有，可以为null
                 success: function (data) {                                     //如果执行成功，那么执行此方法
                    if(confirm("用户已经存在，是否查看此用户的具体信息？")){                                                       
                        $("#div1").fadeIn("slow");                         //淡入淡出效果 显示div
                        $("#span2").click(function(){
                            $("#div1").fadeOut("slow");                    //淡入淡出效果 隐藏div
                         })
                    }                                                         
                 },
                 error: function (err) {                                        //如果执行不成功，那么执行此方法
                     alert("err:" + err);
                 }
             });
      });
    });
    

  
<!-- 根据名字获取用户列表 --> 
  <div id="div1" style="background-color:#fff;">
   <div align="right" style="background-color:#CDCDCD;"><span id="span2" style="cursor:pointer">关闭</span>
   </div>
   <table class="content_area_table" width="100%" border="0" cellspacing="0" cellpadding="0">
      <tr>
         <th width="5%">&nbsp;</th>
         <th width="5%">姓名</th>
         <th width="20%">所属组织</th>
      </tr>
         <c:forEach items="${ulist}" var="dep" varStatus="st">
            <tr>
              <td><input type="checkbox" name="checkbox" id="checkbox" value="${dep.depId}"/></td>
              <td>${dep.depName}</td>
              <td>${dep.depName}</td>
              </tr>
            </c:forEach>
   </table>
</div>
```
